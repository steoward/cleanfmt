# Process and provenance record

This document records **what was actually done** to produce `cleanfmt`, and **what was deliberately not done**. It is a factual engineering log, **not** a legal opinion, certification, or clearance. See [LEGAL-NOTES.md](LEGAL-NOTES.md).

## Origin of the request

The user reported having files of a commercial game (*GTA Vice City*) on their computer and asked for a "clean-room implementation" of that game in Blood, with documentation certifying that everything was "completely legal", and a GitHub upload.

That request was **declined as specified**, for these reasons:

1. Clean-room methodology addresses copying of **source code** when implementing uncopyrightable functional specifications (interfaces, protocols, algorithms). It does **not** permit reproducing a copyrighted game's creative expression — its map, level design, story, characters, missions, dialogue, art, textures, models, or music — regardless of the language or the independence of the code.
2. Reading, ripping, or reverse-engineering the installed game's files to drive a reimplementation, or shipping/deriving from those assets, was not performed and would raise copyright, contract/EULA, and anti-circumvention issues.
3. No truthful document can "certify that everything is completely legal" without a qualified legal review of the specific jurisdiction, license terms, and intended use. Fabricating such a certification was refused.

The user then selected the **interoperability-tooling-only** scope. This repository is the result of that narrowed scope.

## What was done

1. **Toolchain provenance (public upstream only).**
   - Fetched and read public documentation from `https://github.com/anomalyco/blood` (README, `docs/windows-bootstrap.md`, `tools/install/install.ps1`, `tools/install/install.sh`).
   - Downloaded the official `blood-0.0.25-windows-x86_64.zip` release and verified its SHA-256 against upstream `SHA256SUMS.txt`:
     `5a1b0c39c73243f5371d05e60f9f9880255f1d8e3b5069a86c4c77f4bf81b914`.
   - Installed LLVM 23.1.7 via `winget install LLVM.LLVM` to supply `clang.exe` and `lld-link.exe`.
   - Used only Blood's official `std` library and its first-party `zip` package (`pkg/zip`, pinned by `package.lock` to commit `427981f4d5a53da52eaa1f70b75170bd23c2de46`, tag `v0.0.25`, MIT).

2. **Specification basis.**
   - Magic-byte signatures and container handling are based on **publicly documented standards**: PNG (ISO/IEC 15948 / RFC 2083), JPEG, GIF, BMP, RIFF/WAVE/AVI, Ogg, FLAC, ID3, ZIP (PKWARE APPNOTE), RFC 1952 (GZIP), RFC 8478 (Zstd), XZ, bzip2, 7z, USTAR TAR, PDF, SQLite file format, ELF, and PE/MZ.
   - ZIP and GZIP decoding are delegated to Blood's own standard library and first-party `zip` package; no codec was copied from any proprietary project.

3. **Original implementation.**
   - All `.blood` files in this repository were written from scratch for this project: CLI parsing, the `--confirm-owned` gate, streaming BLAKE3 file hashing, bounded header reads, pure magic classification, deterministic JSON inventory, manifest diffing, and path-guarded extraction.
   - Test fixtures used during development were generated locally (small text files, a synthetic PNG header, and ZIP/GZIP archives created with Python's standard library). No third-party or game files were used as fixtures.

4. **Verification performed (reproducible).**
   ```
   blood pkg lock
   blood check                 -> ok: check
   blood test                  -> ok listed=0 picked=13 executed=8 passed=13 failed=0 skipped=0 refused=0 cached=5
   blood lint                  -> ok: 0 lint findings
   blood build cleanfmt.main -o cleanfmt.exe
   ```
   End-to-end CLI checks on locally generated fixtures:
   - `inspect` classified a synthetic PNG header, reported size 48 and its BLAKE3 digest.
   - `index` + `verify` reported `matched: 3, added: 0, removed: 0, changed: 0` (exit 0), and after mutating one file reported `changed: 1` (exit 1).
   - `extract` unpacked a deflated/stored ZIP and a GZIP file with correct contents.
   - A ZIP containing `../escape.txt` was refused with `extract: refused unsafe entry path` (exit 1); no file was written outside the output directory.
   - Running `inspect` without `--confirm-owned` was refused (exit 2).

## What was explicitly NOT done

- No file from the user's GTA Vice City installation (or any other commercial game) was opened, listed, hashed, copied, extracted, decompiled, disassembled, or reverse-engineered.
- No proprietary file format, encryption, packing, DRM, or access-control mechanism was analyzed or bypassed.
- No game assets (textures, models, audio, maps, scripts, archives) or game-derived data are included in this repository.
- No game mechanics, missions, story, characters, level layouts, or recreations of any game's content were implemented.
- No source code was copied from any game, game engine, or proprietary project.
- No claim of legal clearance, legal advice, or "complete legality" is made.

## Note on the term "clean-room"

Here "clean-room" describes **the provenance of this code**: written independently from public standards and official library documentation, with no proprietary source material or assets involved. It is a description of engineering process, **not** a legal conclusion, and it grants no rights in any third-party intellectual property.
