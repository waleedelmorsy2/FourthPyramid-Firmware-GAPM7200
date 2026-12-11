# FourthPyramid GAPM7200 firmware

Verified firmware files for this module. Every file below was checked with SHA-256
against the pin embedded in the vendor tool for this module before inclusion.

## Files

| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `basem2-original.bin` | 11704320 | `6354b32e8b8c6057e2f991cdecf325909f8b5fdbbd748f915697c3e5c4af3e91` |
| `horus-original.bin` | 12206080 | `65df13d36c279b5d7fc0bc29c4744c97e0a8822aebf258c2e991bb61e7fdc8af` |
| `BASEM2-kernel.bin` | 4194304 | `b080f7af9fe420e177779da5a25484c132d326da3f8ce24c8974ffa41566f86e` |
| `HORUS-kernel.bin` | 4194304 | `c22fbc72772c0355331b0308b472b8d25562c124bc57e980e073d07f0d21f5b5` |
| `Breed-reference-UNVALIDATED-on-Horus.bin` | 524288 | `67472b65cde38743659efae1b38c515c7fa32c61384aa8b282c12dc061a5e47b` |

## Provenance & notes

Source: secure transport ORIGINAL assets (gm-original-*/gm-stock-*), revision current.
Pins from server_originals inside Writer.exe (see manifest.json).
The 7200-* IDS assets (basem2/basem/horus kernel+ubi, breed) return 'Unknown asset' (404)
from the server at download time and are therefore not included.

Manifest/pins reference: `manifest.json` in this folder.

Total size: 32823296 bytes. Largest file: 12206080 bytes.
Verify with: `sha256sum -c SHA256SUMS.txt`
