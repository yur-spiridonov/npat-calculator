# NPAt Calculator

**A calculator that knows what it doesn't know.**

Standard calculators — and standard floating-point arithmetic in general — give you a confident-looking number, even when that number has silently lost precision along the way. **NPAt Calculator** is different: it tracks the accumulated computational error through every operation and tells you, digit by digit, how far you can actually trust the result.

> U.S. Patent Pending (USPTO No. 19/254,239)

---

## Why this matters

Try this in any standard calculator or spreadsheet:

```
0.1 + 0.1
```

You'll get `0.2` — looking perfectly clean, hiding the fact that `0.1` itself can't be represented exactly in binary floating point. Most of the time that's fine. But run enough operations — especially subtractions of nearly-equal large numbers (*catastrophic cancellation*) — and those tiny hidden errors can snowball into a completely wrong final answer, with no warning at all.

NPAt Calculator shows you the difference:

```
> 0.1 + 0.1
= 1.999999999999999995e-1
```

The trailing **`5`** isn't noise — it's the format telling you: *this is the midpoint of an uncertainty interval, not an exact value*. A trailing **`0`** means the opposite: the result is exact, with zero accumulated error.

```
> 123*47
= 5.78100000000000000e+3        <- exact (trailing 0)

> 1234567/34567
= 3.571519078890271065e+1       <- inexact (trailing 5)
```

No separate "±" notation, no fine print — the last digit alone tells you everything.

## A real example: catastrophic cancellation, caught in the act

```
> 12345678909876543234 - 12345678909876540000
= 3.23400000000000000e+3
```

Two 20-digit numbers, subtracted to reveal a small difference — the kind of operation that quietly destroys precision in naive arithmetic. NPAt Calculator gets it exactly right (`3234`), *and* would have told you honestly if it couldn't.

## How it works

Every NPAt number is stored as:

```
value = ±K × 2^exp,   with |error| ≤ v × 2^exp
```

`K` is a 63-bit binary significand, `exp` is a binary exponent, and `v` tracks accumulated uncertainty in ULPs. Every arithmetic operation — addition, subtraction, multiplication, division — propagates `v` correctly, including through the trickiest case: catastrophic cancellation during subtraction, where naive error tracking usually breaks down.

## Download

**[⬇️ Download the latest release (Windows x64)](https://github.com/yur-spiridonov/npat-calculator/releases/latest)**

- No installation required
- Fully self-contained (no Visual C++ Redistributable needed)
- Binary distribution — see `LICENSE.txt` in the release archive for terms of use

## Usage

```
Operations:        + - * /
Parentheses:       (2+9)*3
Previous result:   ans
Exit:               Esc, or 'quit' / 'exit'
```

```
> (6+4)/2-7*5
= -3.00000000000000000e+1

> ans + 18
= -1.20000000000000000e+1
```

## What's in this repository

This repository hosts **binary releases only** — the underlying NPAt arithmetic implementation is proprietary and covered by a pending U.S. patent application. If you're interested in commercial licensing or integrating NPAt into your own software, get in touch.

## Contact

📧 npat.arithmetic@gmail.com

---

*NPAt Calculator — high-precision arithmetic calculator (binary distribution). U.S. Patent Pending, USPTO No. 19/254,239.*
