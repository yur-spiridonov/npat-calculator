# NPAt Calculator
**Know exactly which digits in your answer you can trust.**

Standard calculators — and standard floating-point arithmetic in general — give you a confident-looking number, even when that number has silently lost precision along the way. **NPAt Calculator** is different: it tracks the accumulated computational error through every operation and tells you, digit by digit, how far you can actually trust the result.

> U.S. Patent Pending (USPTO No. 19/254,239)

---

## Why this matters

Try this in any standard calculator or spreadsheet:

```
0.1 + 0.1
```

You'll get `0.2` — looking perfectly clean, hiding the fact that `0.1` itself can't be represented exactly in binary floating point. Most of the time that's fine. But run enough operations — especially subtractions of nearly-equal numbers (*catastrophic cancellation*) — and those tiny hidden errors can snowball into a completely wrong final answer, with no warning at all.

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

## Same numbers, different order — one honest answer

Here's a more revealing test: sum the same four numbers, just added in a different order. The catastrophic cancellation itself happens inside the parentheses — the four terms nearly cancel each other out, leaving only a tiny remainder. The `*1e-30` multiplier isn't what causes the cancellation; it's just there to show how far a computed result can drift from the true value at that scale.

```
(0.05591358902276543+0.067543200076-0.12246913505576-0.000987654043)*1e-30
(-0.12246913505576+0.067543200076-0.000987654043+0.05591358902276543)*1e-30
```

The infinite-precision value of this sum is exactly `5.43e-45`.

**Standard C++ `double`** gives two confidently-looking, yet different answers:
```
5.4231792667724938e-45
5.4262150328554528e-45
```

**Excel**, also built on `double`, gives two answers that drift even further from the truth — not because of catastrophic cancellation alone (that's already present in the `double` result above), but because Excel *additionally* caps numeric input at 15 significant digits, silently rounding away the 16th digit of the first term before the calculation even starts. That extra truncation isn't the root cause of the imprecision — it just makes an already-imprecise result drift even further:
```
5.395423691156860000E-45
5.398459457239820000E-45
```

**NPAt Calculator** gives:
```
> (0.05591358902276543+0.067543200076-0.12246913505576-0.000987654043)*1e-30
= 5.42995e-45

> (-0.12246913505576+0.067543200076-0.000987654043+0.05591358902276543)*1e-30
= 5.43005e-45
```

Read in classical ± notation, that's `(5.42995 ± 0.00005)e-45` and `(5.43005 ± 0.00005)e-45` — two overlapping intervals describing the *same* underlying value. The true answer, `5.43e-45`, falls right at their shared boundary. Neither `double` nor Excel gave you any hint that their answers might be unreliable — NPAt tells you exactly how far to trust each one, and both turn out to agree.

## A real example: catastrophic cancellation with 20-digit integers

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

`K` is a 63-bit binary significand, `exp` is a binary exponent, and `v` tracks accumulated uncertainty in ULPs. Every arithmetic operation — addition, subtraction, multiplication, division — propagates `v` correctly, including through the trickiest case: catastrophic cancellation during subtraction, where naive error tracking usually breaks down. Large integer inputs are parsed with exact bit-level precision wherever mathematically possible, rather than the crude rounding most parsers fall back on beyond ~19 digits.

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
