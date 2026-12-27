# cleanfmt

A small, clean-room **format interoperability toolkit** written in [Blood](https://github.com/anomalyco/blood).

It works **only on files you lawfully own or are authorized to process**, and ships **no game assets, no game logic, no proprietary formats, and no decryption or circumvention code**. Every command that touches the filesystem requires an explicit `--confirm-owned` affirmation.

> **Arabic summary:** أداة توافقية عامة بلغة Blood لفحص الصيغ القياسية وفهرسة الملفات والتحقق من سلامتها واستخراج أرشيفات ZIP/GZIP القياسية فقط. لا تحتوي على أي أصول أو منطق أو صيغ خاصة بأي لعبة، ولا تتعامل مع ملفاتك إلا بعد تأكيد صريح `--confirm-owned`. راجع [PROCESS.md](PROCESS.md) و[LEGAL-NOTES.md](LEGAL-NOTES.md) للحدود القانونية الصادقة.

## What it does

| Command | Purpose |
|---|---|
| `inspect <path>` | Standard magic-byte classification (PNG, JPEG, GIF, BMP, RIFF/WAVE/AVI, OGG, FLAC, ID3, ZIP, GZIP, Zstd, XZ, bzip2, 7z, TAR, PDF, SQLite, ELF/PE, UTF-8 text), byte length, streaming BLAKE3 integrity fingerprint, printable-byte percentage, distinct byte count, header hex. |
| `index <dir> <manifest.json>` | Recursively inventory regular files (relative path, size, BLAKE3 digest, detected format) into a deterministic JSON manifest. Symlinks are neither followed nor hashed. Depth, file count, and read bounds are enforced. |
| `verify <dir> <manifest.json>` | Compare a directory to a manifest; report `matched`, `added`, `removed`, `changed` and exit `1` when differences exist. |
| `extract <archive> <outdir>` | Extract standard **ZIP** (stored/deflated) or **GZIP** archives with Zip-Slip / traversal guards, entry-count caps, and decompression size bounds. |

## Build and test

Requires Blood `0.0.25` and Clang 16+ with `lld-link` (Windows), or the corresponding toolchain on macOS/Linux.

```sh
blood pkg lock
blood check
blood test
blood lint
blood build cleanfmt.main -o cleanfmt
```

`package.lock` pins the single first-party dependency `zip` from `anomalyco/blood` at tag `v0.0.25`.

## Usage

```sh
cleanfmt help
cleanfmt inspect ./my-file.png --confirm-owned
cleanfmt index ./my-folder ./inventory.json --confirm-owned
cleanfmt verify ./my-folder ./inventory.json --confirm-owned
cleanfmt extract ./archive.zip ./out --confirm-owned
```

Omitting `--confirm-owned` makes every file-accessing command exit with status `2` and print a refusal.

## Scope and limits

- Only **publicly documented, standard** container/format signatures and ZIP/GZIP decompression are implemented. There is no support for encrypted, obfuscated, or proprietary game archives, and no bypass of any access control.
- Extraction is bounded to 256 MiB input archives, 10,000 entries, and 512 MiB total output; paths containing `..`, backslashes, absolute prefixes, drive letters, or NUL are refused.
- BLAKE3 is used solely as a non-adversarial integrity fingerprint. Blood's cryptography is pre-alpha and unaudited — do not use it for authentication or security decisions.
- `verify` exits `1` on differences by design; that is a normal result, not a crash.

## Legal and provenance documentation

- [PROCESS.md](PROCESS.md) — what was actually done, what was explicitly not done, and reproducible verification steps.
- [LEGAL-NOTES.md](LEGAL-NOTES.md) — scope, non-affiliation, third-party notices, and explicit statement that this is **not legal advice and not a legal certification**.
- [LICENSE](LICENSE) — MIT, covering only the original code in this repository.

## Structure

```
package.blood          manifest (Blood 0.0.25, dep: zip)
package.lock           pinned dependency lock
main.blood             CLI dispatch and --confirm-owned gate
detect.blood           pure magic-byte and byte-statistics classification
digest.blood           streaming BLAKE3 and bounded header reads
manifest.blood         directory walk, JSON manifest, diff
archive.blood          safe ZIP/GZIP extraction and path guards
*_tests.blood          13 Blood tests (pure + MemFs integration)
```
