
# zArchive

**Read, create, and edit archives across zip, 7z, tar, gzip, and the other formats below.**

## Why zArchive?

- **Many formats, one library.** Read, create, and edit zip, 7z, tar, gzip, bzip2, xz, zstd, cab, rar, lzh, uue, rez, and ArchiveZ. Writing through another creator is how one format becomes another.
- **Independent binaries.** zArchive has independent binaries and does not rely on other external software or binaries. The Python, Rust, and C# packages are the same: each one carries those binaries and does not call out to another program.
- **Only what a format really supports.** Reader, creator, and editor are separate. Traits say which of those apply, and whether the archive is a tree or can encrypt.
- **A volume, not only a file.** Mount the archive, open nested archives along a path, and stage adds, renames, and deletes that commit together or roll back.
- **Codecs stay honest.** Decompress and decrypt are chosen separately. If compression would grow a member, it is stored instead.
- **Python, Rust, and C# use that same library.** Each package carries the native binaries, including hardware accelerations, and is free to use in commercial applications without modification.

Format support sits under three separate interfaces, and a format can implement any subset of them. `CArchiveFileSystem` mounts an archive as a volume on top of those interfaces.

```text
                ┌────────────────────────────────────────────┐
                │             CArchiveFileSystem             │
                │ mount · open · rename · move · delete      │
                │ create folder · enumerate · nested         │
                └─────┴───────────────┴───────────────┴──────┘
                      ▲               ▲               ▲
                ┌────────────┐  ┌────────────┐  ┌────────────┐
                │IArchive    │  │IArchive    │  │IArchive    │
                │Reader      │  │Creator     │  │Editor      │
                │ open · read│  │ create     │  │ staged edit│
                └────────────┘  └────────────┘  └────────────┘
                          ▲          ▲          ▲
                ┌─────────┴──────────┴──────────┴─────────────┐
                │ zip · gzip · bzip2 · xz · zstd · tar        │
                │ 7z · cab · rar · lzh · uue · rez · ArchiveZ │
                └─────────────────────────────────────────────┘
```

---

## Design principles

1. **Three roles, independently implemented.** A format implements only what it genuinely supports.
2. **Capabilities are declared, not assumed.** Traits and runtime ids say what is real.
3. **Separable concerns.** Decode and decrypt are independent; codecs are per-member.
4. **Reversible edits.** A staged batch commits together or rolls back.
5. **Correctness over ratio.** Never store a larger compressed member than the original.
6. **Independent binaries.** The library's own binaries do the work. They do not rely on other external software or binaries.

---



## Three interfaces, independently implemented

Format support sits under three separate interfaces:


| Interface         | Responsibility                              |
| ----------------- | ------------------------------------------- |
| `IArchiveReader`  | Open and read members.                      |
| `IArchiveCreator` | Create a new archive.                       |
| `IArchiveEditor`  | Modify a tree before the file is rewritten. |


A format can implement **any subset** of those three. Nothing pretends to be more than it is.

`CArchiveClasses` registers each format as a kin-document processor with three runtime ids: reader, editor, creator. Callers ask those independently through `CheckFileReadableByExt`, `CheckFileCreatableByExt`, and `CheckFileEditableByExt`.

`CArchiveFile` sniffs the stream — `IsFormat` on several readers, with extension as a fallback — and wires the matching trio. `CArchive::SaveAs` then replays any reader through a different creator, so **conversion between formats is the same operation as writing.**

---



## Format traits

Traits on each format declare what it actually is:


| Trait                  | Meaning                                   |
| ---------------------- | ----------------------------------------- |
| `ARC_TRAIT_INTERIORFS` | Has an interior directory tree.          |
| `ARC_TRAIT_ENCRYPTION` | Can encrypt.                              |



| Format   | Interior tree | Encryption |
| -------- | ------------- | ---------- |
| gzip     | —             | —          |
| bzip2    | —             | —          |
| xz       | —             | —          |
| zstd     | —             | —          |
| UUE      | —             | —          |
| ZIP      | ✓             | ✓          |
| 7z       | ✓             | ✓          |
| RAR      | ✓             | ✓          |
| tar      | ✓             | —          |
| cab      | ✓             | —          |
| lzh      | ✓             | —          |
| Rez      | ✓             | —          |
| ArchiveZ | ✓             | ✓          |


A row with no interior tree is a single-payload stream. The rest are trees.

---



## Filesystem

`CArchiveFileSystem` mounts an archive as a volume. It uses the same kind of file-system interface a game engine uses for a disk volume:

- open, rename, move, delete
- create folder
- enumerate with filters
- mount read-only

It is published as a plugin slot (`UDE_GetFileSystem`), so other code can treat an archive path as a volume.

### Walking into nested archives

With `ARCFS_OPT_EMBEDARC`, a path component that is itself an archive is opened as the **next volume**:

```text
backup.zip/inner.tar.gz/documents/report.pdf
```

`FindOpenFileArchive` walks the path, builds a section stream over that member, and continues the lookup inside it. The file node keeps that nested archive open.

Members are marked `FILE_ITEM_CORRUPTED` or `FILE_ITEM_ENCRYPTED` as they are read.

---



## Staged editing

`IArchiveEditor` changes the tree **before** the file is rewritten. Nothing is half-applied.

- **Add** a member from a disk path, an `IStream`, a memory block, or an empty placeholder.
- **Rename, restamp, and change attributes** through `SetItemInfo`.
- **Delete** moves the node into a shadow tree. `RecoverItem` puts it back. `GetItemState` reports `AIES_DELETED` or `AIES_MODIFIED`.
- **Edit member bytes** with `CreateStream` / `DestroyStream(commit)`. `STREAM_OPEN_EDITED` makes those unflushed streams visible to a reader.
- **Apply or drop the batch** with `Commit` and `Revert`. `GetModifiedParts` distinguishes metadata changes from content changes.
- `GetCotypeReader` is a second reader bound to the edited view.

ZIP's editor is the one that finishes the job: after the base commit it rewrites the central directory and end header, and it can change the archive comment. ArchiveZ's `CzEditor::Commit` and `Revert` return immediately, so that format's editor is a stub — an honest declaration, not a hidden failure.

---



## Member files are codec streams

Opening a member file does not dump a blob.

`OpenStream` takes `STREAM_OPEN_DECODE` and `STREAM_OPEN_DECRYPT` **separately**, so a caller can read compressed ciphertext or plaintext.

`CArchiveStream` is a codec stream: read and write run the compress and encrypt codecs named on that item. Each open duplicates the backing stream and seeks to the member offset, so **concurrent readers do not share one file position.**

### Embedded bytes or links

A member is either:

- `FITYPE_EMBED` — embedded bytes: offset, stored size, original size, codec flags.
- `FITYPE_LINK` — a link to an external path.

New content can come from a file, an `IStream`, or a memory block. `IArchiveStreamInfo` exposes stored size, position inside the archive, and compression ratio. Streams can also be memory-mapped through `BeginMemorylize`.

### Per-member codecs

On create, each `IArchiveSaveItem` names its **own** compress and encrypt algorithm. `CCodecAlgMgr` resolves those names to codec plugins.

**Honest storage:** `ACO_SIZECHECK` (on by default) compares the compressed size with the original and, when compression grows the member, rewrites it as **stored**. The ZIP writer cites BZ2 and LZMA on SWF as the case this is for.

A ZIP member stays **Stored** until the caller names Deflate, BZ2, or LZMA, and it can take a compress level. A member password is ZipCrypto. That member can also carry a comment, an extra field, a Unix mtime, and a Unix mode; reading it back reports those and the CRC. The archive comment is its own field. A tar member stores the Unix mtime and mode. Python `writestr` and Rust `write_bytes_ex` pass these options; `set_comment` sets the archive comment.

### Solid archives and passwords

- `ARCATTR_SOLID` and `IsSolid()` describe solid archives, where members share one compressed stream.
- Passwords go through `ISecretKeyGet` / `ISecretKeySet` rather than a string on the archive object.
- `ARCATTR_NEEDPWD` marks archives that require one.
- `VerifyItem` checks a member **without extracting it**.

---



## Self-extract executables

`CSelfExtractExe` appends a payload to a Windows EXE or DLL:

```text
┌────────────────┬─────────┬────────┬──────────────┬─────────────┬───────┐
│ original file  │ payload │ header │ content size │ header size │ magic │
└────────────────┴─────────┴────────┴──────────────┴─────────────┴───────┘
```

The header can require a password, stored as a hash, and the payload stream can sit on a codec stream. The same class can detect that trailer, attach it as a content stream, or strip it with `Remove` so the executable is restored.

---



## Asynchronization around the archive

Extraction and "save as" are tasks, not only blocking calls.

- `CArchiveExtractTask` walks the tree breadth-first on a thread pool, with separate locks for fetching the next node and for editing the tree. Extract options preserve timestamps. `ExtractAllFiles` can return the paths that failed, and a progress callback is available.
- `CArchiveSaveAsTask` is the matching multi-threaded writer.
- `SetCurrentDirectory` pairs an archive-relative folder with a disk folder so `WriteItems` can pour a filesystem enumeration in while keeping both hierarchies.

---



## Integration with other languages

Python, Rust, and C# use this library to read, extract, check, and create the formats above, including its hardware accelerations. `ArchiveReader` opens an existing archive. `ArchiveWriter` creates one. Each package covers:

- identify
- list
- read
- verify
- extract
- create
- create self-extract package on Windows

Filesystem mounts, staged edit, per-member codecs, and cross-format `SaveAs` stay on the C++ interfaces.

### Python package

[zarchive-py](https://pypi.org/project/zarchive-py/) is the Python package. The installed wheel carries the native library for the platform it was built on. Import it as `zarchive_py`. Python 3.8 or newer is required. `Archive` is the format-specific wrapper (`ZipArchive`, `SevenZArchive`, and the other classes in `zarchive_py`).

```bash
pip install zarchive-py
```

```python
import zarchive_py

with zarchive_py.ArchiveReader("backup.zip") as arc:
    print(arc.namelist())
    text = arc.read("notes.txt")

zarchive_py.create_archive("out.zip", entries=[("notes.txt", b"hello")])
```

The package is free to use, including in commercial applications, without modification. Modification and other commercial cooperation are available by agreement with the author. The license is [zarchive-py-LICENSE](https://github.com/lib-main/zArchive/blob/main/zarchive-py-LICENSE.md). Third-party libraries stay under their own licenses, listed below.

### Rust package

[zarchive-rust](https://crates.io/crates/zarchive-rust) is the Rust package. A program links the native library for Windows, Linux, or Android when it is built. Import it as `zarchive_rust`. Rust 1.70 or newer is required.



```bash
cargo add zarchive-rust
```

```rust
use zarchive_rust::ArchiveReader;

let mut archive = ArchiveReader::open("backup.zip")?;
println!("{:?}", archive.namelist()?);
let text = archive.read("notes.txt")?;

zarchive_rust::create_archive("out.zip", &[("notes.txt", b"hello")], &[], None)?;
```

The package is free to use, including in commercial applications, without modification. Modification and other commercial cooperation are available by agreement with the author. The license is [zarchive-rust-LICENSE](https://github.com/lib-main/zArchive/blob/main/zarchive-rust-LICENSE.md). Third-party libraries stay under their own licenses, listed below.

### C# package

[zarchive-csharp](https://www.nuget.org/packages/zarchive-csharp) is the C# package. This release is `0.0.1b2` (`0.0.1-beta.2` on NuGet). Import the namespace `ZArchive`. .NET Standard 2.1 is required, which means .NET Core 3.0, .NET 5, or newer.

The nupkg carries `zarchive-csharp.dll` and the native library for each runtime below. The first call loads that library. `ZArchiveLibrary.LibraryFile` reports the path that was loaded. `AddSearchDirectory` adds another folder to the search.

| Runtime | Native library |
| --- | --- |
| `win-x64` | `zArchive.dll` |
| `linux-x64` | `libzArchive.so` |
| `osx-x64`, `osx-arm64` | `libzArchive.dylib` |
| `android-arm64`, `android-arm`, `android-x64`, `android-x86` | `libzArchive.so` |
| `ios-arm64`, `iossimulator-arm64`, `iossimulator-x64` | `libzArchive.so` |

```bash
dotnet add package zarchive-csharp
```

`ArchiveReader` opens an existing archive. `ArchiveWriter` creates one. Pass a format id, or omit it and let the output extension select the format. The ids are the `ZArchiveLibrary` constants: `ArchiveZip` (`zip`), `Archive7z` (`7z`), `ArchiveTar` (`tar`), `ArchiveGz` (`gz`), `ArchiveBz` (`bz`), `ArchiveRar` (`rar`), `ArchiveCab` (`cab`), `ArchiveLzh` (`lzh`), `ArchiveZa` (`za`), `ArchiveUue` (`uue`), `ArchiveRez` (`rez`), `ArchiveXz` (`xz`), and `ArchiveZstd` (`zst`). Failures throw `ZArchiveException`.

```csharp
using System.Collections.Generic;
using ZArchive;

using (ArchiveWriter writer = ArchiveWriter.Create("out.zip", ZArchiveLibrary.ArchiveZip))
{
    writer.WriteFolder("docs");
    writer.WriteText("docs/readme.txt", "hello");
    writer.WriteBytes("empty.txt", new byte[0]);
    writer.WriteFile("on-disk.txt", "on-disk.txt");
    writer.Finish();
}

using (ArchiveReader archive = ArchiveReader.Open("out.zip"))
{
    foreach (string name in archive.NameList())
        System.Console.WriteLine(name);

    string text = archive.ReadText("docs/readme.txt");
    byte[] bytes = archive.Read("on-disk.txt");
    VerifyResult verify = archive.Verify();
    archive.ExtractFile("on-disk.txt", "extracted");
    archive.ExtractFolder("docs", "extracted");
    archive.ExtractAll("extracted-all");
}

bool isArchive = ZArchiveLibrary.Identify("out.zip");
```

`CreateArchive` writes memory entries and disk files in one call. The file list is pairs of disk path and archive name. `Extract` opens an archive, extracts it, and closes it. `CreateEmpty` writes an empty archive of the given type. `WriteMinimal7z` writes a one-member 7z.

```csharp
using System.Collections.Generic;
using System.Text;
using ZArchive;

var entries = new List<KeyValuePair<string, byte[]>>
{
    new KeyValuePair<string, byte[]>("notes.txt", Encoding.UTF8.GetBytes("hello"))
};
var files = new List<KeyValuePair<string, string>>
{
    new KeyValuePair<string, string>("on-disk.txt", "on-disk.txt")
};
ZArchiveLibrary.CreateArchive("out.7z", entries, files, ZArchiveLibrary.Archive7z);

long extracted = ZArchiveLibrary.Extract("out.7z", "extracted");
ZArchiveLibrary.CreateEmpty("empty.rar", ZArchiveLibrary.ArchiveRar);
```

`ArchiveReader` lists, reads, checks, and extracts:

- `NameList` and `InfoList` list members. `ArchiveInfo` carries the member name, whether it is a folder, and the file size.
- `FileCount`, `FolderCount`, `Filename`, and `IsSolid` describe the open archive. `Path` is the archive file.
- `Contains`, `ContainsFile`, and `ContainsFolder` test a member path. `GetInfo` returns one member.
- `Read` returns the member bytes. `ReadText` decodes those bytes as UTF-8.
- `Tree` builds an `ArchiveNode` from the member list. `Find` walks a member path. `ListDir` lists one folder. `Walk` visits every folder and returns each folder's child names in an `ArchiveWalk`.
- `Verify` checks every member and returns a `VerifyResult` (`Ok`, `Good`, `Bad`). `VerifyFile` checks one member.
- `ExtractAll`, `ExtractFile`, `ExtractFolder`, and `ExtractItem` write members to a disk folder and return how many items were written. The extract option `ZArchiveLibrary.ArcExtractTimestamp` keeps timestamps and is the default (`ArcExtractDefault`). `ArcExtractNone` skips timestamps. Each of those calls stores its destination with `SetExtractPath`. `ExtractPath` reads that folder back.

`ArchiveWriter` builds a new archive:

- `WriteText` and `WriteBytes` add a member from memory. `WriteText` encodes the string as UTF-8.
- `WriteFile` copies a disk file under an archive name. `WriteFolder` adds an empty folder.
- `Finish` writes the archive and returns the count that format's creator reports. For zip that count is the number of directory items written. `Dispose` calls `Finish` when `Finish` has not already run.

`FormatInfos` lists the formats the native library registered. Each `FormatInfo` has a display name, an archive type id, extensions, and `Creatable`. `FormatCount` is the length of that list. `FormatFromPath` asks the native library which type a path is, then falls back to the extension. `ExtensionArchiveType` uses only the extension. Recognized extensions include `zip`, `jar`, `pak`, `pk3`, `pk4`, `7z`, `tar`, `gz`, `tgz`, `bz`, `bz2`, `rar`, `cab`, `lzh`, `ice`, `za`, `uue`, `rez`, `xz`, `txz`, `zst`, and `tzst`. `Identify` reports whether a file is an archive this library can open.

`LibraryName`, `LibraryDescription`, and `LibraryVersion` read the native library's own identity. `Version` is the package version string `0.0.1b2`. `Deinitialize` and `DeinitializeAll` tear down native globals. Call `DeinitializeAll` when the process is finished with the library.

On Windows, a self-extract trailer can be attached to an executable or DLL. `SelfExtractSupported` reports whether this build of the native library can do that. `SelfExtractAppend` stores a payload and returns the size written into the trailer. `SelfExtractCheck` detects a trailer. `SelfExtractRead` returns the payload bytes. `SelfExtractRemove` strips the trailer and restores the original file.

The package is free to use, including in commercial applications, without modification. Modification and other commercial cooperation are available by agreement with the author. The license is [zarchive-csharp-LICENSE](https://github.com/lib-main/zArchive/blob/main/zarchive-csharp-LICENSE.md). Third-party libraries stay under their own licenses, listed below.

---


# Disclaimer



## Third-party notices

**Library:** zArchive

zArchive compiles third-party compression code into its native library. On Unix the libraries below are compiled into `libzArchive`. On Windows the same codecs are used through zArchive and its zLibs sibling libraries.

This notice identifies that third-party code. It does not replace the license of zArchive or of any library listed here. Each component remains under the terms stated in its own sources.

The other zLibs libraries linked or compiled into the same binary (including zCode, zMemLib, and UDE) are part of this project. They are not third-party software.

## Libraries compiled into the native binary


| Library          | Version in this tree     | Copyright                                               | License                                    | Role                                                        |
| ---------------- | ------------------------ | ------------------------------------------------------- | ------------------------------------------ | ----------------------------------------------------------- |
| zlib             | 1.2.3 (18 July 2005)     | Copyright (C) 1995–2005 Jean-loup Gailly and Mark Adler | zlib License                               | Deflate and gzip                                            |
| bzip2 / libbzip2 | 1.0.3 (15 February 2005) | Copyright (C) 1996–2005 Julian R Seward                 | bzip2 License                              | bzip2                                                       |
| LZMA SDK         | 26.03                    | Igor Pavlov. Public domain                              | Public domain                              | LZMA and xz                                             |
| zstd             | 1.5.5                    | Copyright (c) Meta Platforms, Inc. and affiliates       | BSD or GPLv2                               | zstd                                                    |
| pklib            | 2003                     | Copyright (c) Ladislav Zezula 2003                      | No license text is included with this copy | PKWARE implode / explode                                    |




## zlib

Copyright (C) 1995–2005 Jean-loup Gailly and Mark Adler.

Permission is granted to anyone to use this software for any purpose, including commercial applications, and to alter it and redistribute it freely, subject to the following restrictions:

1. The origin of this software must not be misrepresented; you must not claim that you wrote the original software. If you use this software in a product, an acknowledgment in the product documentation would be appreciated but is not required.
2. Altered source versions must be plainly marked as such, and must not be misrepresented as being the original software.
3. This notice may not be removed or altered from any source distribution.

Jean-loup Gailly and Mark Adler.  
The data format used by zlib is described by RFC 1950 (zlib), RFC 1951 (deflate), and RFC 1952 (gzip).

## bzip2 / libbzip2

Copyright (C) 1996–2005 Julian R Seward. All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that:

1. Redistributions of source code retain the copyright notice, the conditions, and the disclaimer.
2. The origin of the software is not misrepresented. You must not claim that you wrote the original software. An acknowledgment in product documentation is appreciated but not required.
3. Altered source versions are plainly marked as such, and are not misrepresented as the original software.
4. The name of the author is not used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE AUTHOR "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE, ARE DISCLAIMED. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

Julian Seward. This program is based on the work of Mike Burrows and David Wheeler.

## LZMA SDK

LZMA SDK 26.03 is written and placed in the public domain by Igor Pavlov.

The native build compiles `Alloc.c`, `LzFind.c`, `LzmaDec.c`, and `LzmaEnc.c` for LZMA, and `7zCrc.c`, `XzCrc64.c`, `Xz.c`, `XzDec.c`, `XzEnc.c`, `Lzma2Dec.c`, `Lzma2Enc.c`, `Delta.c`, `Sha256.c`, `Sha256Opt.c`, `Bra.c`, and `Bra86.c` for xz. Those files are marked public domain. zArchive does not compile the rest of the 7-Zip sources.

Anyone is free to copy, modify, publish, use, compile, sell, or distribute the original LZMA SDK code, in source or binary form, for any purpose, commercial or non-commercial, and by any means.

`Sha256.c` is based on public-domain SHA-256 by Wei Dai. Other upstream code based on Dmitry Shkarin's PPMd var.H (2001) is not compiled here.

[https://www.7-zip.org/sdk.html](https://www.7-zip.org/sdk.html)

## zstd

zstd 1.5.5. Copyright (c) Meta Platforms, Inc. and affiliates. All rights reserved.

The sources are dual-licensed. This build uses the BSD license in `extlib/zstd/LICENSE`. GPLv2 is the other choice, in `extlib/zstd/COPYING`.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that:

1. Redistributions of source code retain the copyright notice, the conditions, and the disclaimer.
2. Redistributions in binary form reproduce the copyright notice, the conditions, and the disclaimer in the documentation or other materials provided with the distribution.
3. The names Facebook, Meta, and the contributors are not used to endorse or promote products derived from this software without specific prior written permission.

## pklib

Copyright (c) Ladislav Zezula 2003. Extracted from StormLib.  
Licensed under the MIT License. See the StormLib license for the full text.  
The source files contain a legacy copyright string referencing PKWARE Inc. and U.S. Patent 5,051,745. This string is metadata from the original algorithm, not a license claim over Zezula's independently written implementation.

## Formats that are not separate libraries

Support for these formats is zArchive code. The library does not include UnRAR, libmspack, Info-ZIP, or the 7-Zip application. A format name here means the file format zArchive reads and writes.

## No warranty

The third-party components are provided under their own terms, without warranty from their authors. zArchive does not change those terms.

---

# Feedback and bug reports

Send feedback and bug reports to the [zArchive repository](https://github.com/lib-main/zArchive) or wirte to the [author](mailto:leonzh.work@outlook.com).

Open an [issue](https://github.com/lib-main/zArchive/issues) for a bug. Name the platform, the archive format, and what you expected. Questions and suggestions go to the same place.