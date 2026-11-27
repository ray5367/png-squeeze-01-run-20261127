# png-squeeze-01-run-20261127 — Screen + brute-filter PNG squeezer

Lossless re-encoder for 1280×720 RGBA8 screenshots (make.fun competition
`png-squeeze-01-run-20261127`). For each image it screens the candidate PNG
forms (palette by count / by luminance, or a single channel form) and filter
choices (fixed, minsum, pairs, brute-force per row) at zlib level 6, then
re-deflates the winner's filtered data under five zlib settings and keeps the
smallest total file.

Run: `node main.ts` (Node 22, builtins only). Reads
`$MAKEFUN_INPUT_DIR` (default `/input`), writes `$MAKEFUN_OUTPUT_DIR`
(default `/output`), one `image.png` per instance id.

Measured on the kit practice set: 557,776 bytes total, score 705,347
(8/8 exact); set A 445,553 / 713,710; set B 1,351,646 / 710,534;
set C 1,432,684 / 705,553. Fixed work only — no clock reads, no randomness —
so two runs produce byte-identical output.
