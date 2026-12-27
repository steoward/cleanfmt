# Legal notes and scope

**This document is not legal advice and is not a legal certification.** No determination has been made that any particular use of this tool, or any particular data processed with it, is lawful. For a legal opinion, consult a qualified attorney in the relevant jurisdiction.

## License of this repository

The original code in this repository is released under the [MIT License](LICENSE). That license covers **only** the work authored here. It does **not** grant any license to, or any rights in, third-party games, file formats, assets, or software.

Third-party components:
- [Blood](https://github.com/anomalyco/blood) — MIT license; standard library and compiler.
- `zip` first-party Blood package (`pkg/zip` in `anomalyco/blood`, pinned in `package.lock`) — MIT license.
- LLVM / Clang / lld — used as build toolchain only, Apache 2.0 with LLVM Exceptions; not redistributed here.

## No affiliation

This project is independent and is **not affiliated with, endorsed by, or sponsored by** Rockstar Games, Take-Two Interactive, or any other game publisher. No game trademarks, logos, characters, or assets are used.

## Limits of a clean-room implementation

- A clean-room process addresses **independent authorship of code**; it does not make it lawful to reproduce protected creative expression (such as a game's world, art, story, characters, missions, dialogue, or music), and it does not override contractual terms (EULA) or anti-circumvention law.
- This tool intentionally implements **no** game-specific logic, **no** proprietary formats, and **no** decryption or circumvention of technical protection measures.

## User responsibility and the `--confirm-owned` gate

Every command that accesses the filesystem requires `--confirm-owned`. This is a **provenance safeguard** to make the operator explicitly affirm that they lawfully own or are authorized to process the target data. It is **not** a legal check and does **not** transfer or confirm any rights. You are solely responsible for the files you choose to inspect, index, verify, or extract, and for complying with applicable law and license terms.

## Security note

Blood `0.0.25` is pre-alpha; its cryptography (including BLAKE3 in `std.hash`) is documented as unaudited. The digest produced by `cleanfmt` is an **integrity fingerprint for comparing your own copies**, not a cryptographic signature, authentication mechanism, or security guarantee.
