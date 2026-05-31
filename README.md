# COSS - Compressed Stream Scanner

**COSS** (Compressed Stream Scanner) is a utility for detecting and extracting compressed data streams from arbitrary files.

It can be used to analyze game assets, archives, executable files, firmware images, and other binary data containing embedded compressed streams.

## Supported Compression Formats

* Deflate

## Planned Support

* LZ4
* LZO
* Zstandard (ZSTD)
* Oodle (Kraken, Leviathan, Mermaid, Selkie)
* LZMA

## Command Line Options

| Option                 | Description                            |
| ---------------------- | -------------------------------------- |
| `-i`, `--input <file>` | Input file to scan                     |
| `-o`, `--output <dir>` | Output directory for extracted streams |
| `-x`                   | Extract detected streams               |
| `-e`                   | Remove extracted streams               |
| `-l`, `--log <file>`   | Write log output to file               |
| `-s`                   | Silent mode (show results only)        |
| `-h`, `--help`         | Display help information               |

## Example

Scan a file for compressed streams:

```bash
coss.exe -i BigFile.pck
```

Extract all detected streams:

```bash
coss.exe -i BigFile.pck -x -o extracted
```

## Support the Project

[![Support on Patreon](https://c5.patreon.com/external/logo/become_a_patron_button.png)](https://www.patreon.com/Shegorat)

If you find this project useful, consider supporting development on Patreon.
