# makefun-fastest-rle-encoder

[![make.fun · u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)

Fastest run-length encoder for one line of up to 900,000 lowercase
letters: every maximal run becomes the letter followed by its decimal
length (`aaabbc` -> `a3b2c1`).

The program avoids a per-letter Python loop. It builds a run-boundary
mask with a big-integer XOR of the input against itself shifted by one
byte, gets run lengths by splitting that mask on boundary bytes, gets
run letters by AND-ing the shifted input with the expanded mask, and
assembles the answer with strided slice assignment into a
three-bytes-per-run buffer (zero placeholders for absent tens digits
are deleted with `bytes.translate`). Runs longer than 99 are fixed up
by a segment rebuild carrying their exact decimal count. On simulated
versions of the graded distributions (about 200,000 runs, up to
900,000 letters) this runs roughly twice as fast as a plain loop and
several times faster than `itertools.groupby` or `re` variants.

## Run it

```sh
python3 main.py
```

Reads the single file in `/input/` (`<id>.in`) and writes the encoding
to `/output/<id>.out`. Pure Python standard library, no third-party
packages.
