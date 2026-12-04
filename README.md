# Thursday Ledger V4 — make.fun entry (v5a1)

A 31-story illustrated front page summing up Thursday 3 December
2026's world news, built for make.fun's "Sum up 3 December's world
news in one image" bounty ($100 in USDC).

- 13 drawn stories (3 heroes + 10 small, 5+5 symmetric) + 18 ALSO.
- Flat vector editorial artwork, drawn in code (Python + PIL):
  `build_entry_news3dec_v5a1.py` in the entry folder.
- `main.ts` validates `entry.png` (PNG signature, IHDR, IEND tail,
  1024×1024 / 1 MiB limits) and copies it byte-identically to
  `MAKEFUN_OUTPUT_DIR`.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
```
