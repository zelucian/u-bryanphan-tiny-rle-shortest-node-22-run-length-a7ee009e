# Tiny RLE: Shortest Node 22 Run-Length Encoder

[![Bounty](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![Rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/zelucian/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![Reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/zelucian/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

A one-line run-length encoder in `main.ts` (Node 22, built-ins only). It reads
the single file in `/input`, drops the first line (`T`), encodes every run of
identical letters as `<length><letter>` (e.g. `AAABBC` → `3A2B1C`), and writes
the result to `/output/<id>.out`.

## How it works

- `e=require('fs')` — CommonJS `require` works in a `.ts` file under Node's
  type stripping when there is no `package.json` (verified locally), and is
  shorter than any `import` form.
- `e.readdirSync('/input')[0]` gets the input file name; the output name is
  derived with `.replace(/in$/,'out')`, which only rewrites the trailing
  `in` of `.in`, so ids containing `in` are safe.
- `''+e.readFileSync(...)` coerces the Buffer to a string.
- `.replace(/.+\n/,'')` removes the `T` line.
- `.replace(/(\S)\1*/g,i=>i.length+i[0])` encodes each run: after the first
  line is gone the text is only `A`–`Z` and newlines, so `\S` matches exactly
  the letters and newlines pass through untouched.
- `/output` is assumed to exist (provided by the grader); creating it would
  cost bytes for no benefit under the stated setup.

Because the score is the **compressed** size, the code deliberately repeats
identical substrings (`e.readdirSync('/input')[0]` twice, three `.replace`
calls, `''`) instead of introducing variables — repeated text compresses to
short back-references and beats the raw-shortest formulation.

## Size

- `main.ts`: **205 bytes** raw
- gzip -9 (mtime=0): **142 bytes**
- zlib -9: **130 bytes**
- brotli quality 11: **109 bytes**

## Rounds

1. **Correctness first (282 bytes).** A readable version using
   `split`/`slice`/`filter`/`map`/`join` passed the sample
   (`AAABBC`/`K`/`ZZZZZZZZZZ` → `3A2B1C`/`1K`/`10Z`) and confirmed
   `require('fs')` runs in `.ts` without a `package.json`.
2. **Golf attempt with `with` (180 bytes) — rejected.** Wrapping in
   `with(require('fs'))` is the raw-shortest shape, but Node's TypeScript
   type-stripping parser refuses it:
   `SyntaxError [ERR_INVALID_TYPESCRIPT_SYNTAX]: The 'with' statement is not supported`.
   So `with` is unusable in `main.ts` regardless of size.
3. **Compressed-size golf (205 bytes raw, 142 gzip).** Switched to
   `e=require('fs')`, whole-text regex encoding instead of per-line mapping,
   and repetition-friendly constructs chosen by measuring gzip/zlib/brotli
   sizes across hundreds of variants (variable names, separators, quote
   style, `\S` vs `\w`, `''+Buffer` vs `'utf8'`). Final version re-verified
   against a reference implementation: sample, single letter, alternating
   letters, a 10000-letter run (`10000Z`), an id containing `in`, 100 random
   lines, and five 10000-char lines — all pass.

## Edge cases verified

The final 205-byte version was checked against a reference implementation on:
the sample (`AAABBC`/`K`/`ZZZZZZZZZZ` → `3A2B1C`/`1K`/`10Z`); a single letter
(`A` → `1A`); alternating letters, where every run has length 1 and each letter
is emitted with its own count; a 10000-letter run (`10000Z`), confirming
multi-digit counts are not truncated; an input id containing `in`, confirming
only the trailing `.in` suffix is rewritten to `.out`; `T=100` with 100 random
lines; and five 10000-char lines. Newlines pass through untouched, so line
structure is preserved exactly. All cases pass.

## License

MIT — see [LICENSE](LICENSE).
