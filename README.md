# clover

Property-based testing for [Idyll](https://github.com/idyll-org/Idyll). You
state a property, and it is checked on many random inputs. If an input breaks
it, that input is shrunk to a small one that still does.

This package is a port of Rust's
[`quickcheck`](https://github.com/BurntSushi/quickcheck) 1.0.3. It shrinks
failing inputs exactly as the crate does, and it reports failures in the
crate's words.

## AI disclosure

Clover is written with AI coding agents: Anthropic's Claude, through Claude
Code. Most of the code, the tests, the documentation and the commit messages in
this repository were written by an agent, under the direction of the project's
author, who decides the design and what goes in. Read it, and rely on it, with
that in mind.

## Install

In `Idyll.toml`:

```toml
[dependencies]
Clover = { git = "https://github.com/idyll-org/Clover", branch = "main" }
```

## Use

```idris
use Std.Random (withSeed)
use Std.Collections.Vector (Vector)
use Std.Collections.Vector as V
use Clover (TestResult, forAll, forAll2, vector, int, fromBool, quickCheck, quicktest, quickcheck, failedMessage)

-- Wrong: a vector's first element is not always its largest.
firstIsLargest : Vector Int -> TestResult
firstIsLargest xs =
  case V.head xs of
    Just first -> fromBool (V.all (\(x : Int) -> x <= first) xs)
    Nothing -> fromBool True

report : () -> String ! Process
report u =
  let settings = quickCheck () in
  case withSeed 1 (\(v : ()) -> quicktest settings (forAll (vector int) firstIsLargest)) of
    Ok n -> "passed ${n} tests"
    Err r -> failedMessage r
-- "[quickcheck] TEST FAILED. Arguments: ([0, 1])"

-- In a test, `quickcheck` fails the test with that message:
@test
additionCommutes : () -> () ! {Test, Random, Process}
additionCommutes u = quickcheck (forAll2 int int (\(x : Int) (y : Int) -> fromBool (x + y == y + x)))
```

### Generating and shrinking

The crate uses a trait for this. Here an `Arbitrary a` is a record: a
generator, `Gen -> a ! Random`, and a shrinker, which returns a lazy
`Shrinks a` (`Done`, or `More x rest`). `generate a g` and `shrinkWith a x`
use one.

- `int`, `int8`, `int16` and `int32`
- `uint8`, `uint16`, `uint32` and `uint64`
- `float` and `float32`
- `bool`, `char`, `string` and `unit`
- `maybe a` and `result a b` (`Ok` from `a`, `Err` from `b`)
- `vector a`, `list a` and `array a`
- `tuple2`, `tuple3` and `tuple4`

You can make your own with `arbitraryOf generate shrink`, `mapArbitrary to from
a`, and `withoutShrinking a`. The crate's shrinkers are here as
`signedShrinks least x` and `unsignedShrinks x`. `choose xs` picks one of `xs`.

Generators perform the `Random` effect. If you don't handle it, the
runtime supplies real randomness, as the crate does. Wrap a run in
`withSeed n` to get the same inputs every time.

### Properties and running them

- A test returns a `TestResult`:
  - `fromBool b`, `passed` or `failed`;
  - `discard`, which counts as neither;
  - `error message`, a failure with a message;
  - `fromResult r`, for a test that gives a `Result`.

  `testStatus`, `testArguments` and `testErr` read one.
- `forAll a test` turns a test into a `Property`. `forAll2` and `forAll3` take
  a test of two or three arguments and list each argument separately when it
  fails. `forAllShown` lets you choose how arguments are written; the others
  write them with the `Shown` trait (`[1, 2]` for a vector, `Just(1)`,
  `(1, x, c)` for a tuple, a string as it is), which you can give your own
  types.
- `quickCheck ()` returns the crate's settings: 100 tests, at most 10,000 tries,
  and generator size 100. The `QUICKCHECK_*` environment variables change them,
  as they do for the crate, and so do `setTests`, `setMaxTests`,
  `setMinTestsPassed` and `setGen`.
- `quicktest settings property` returns `Ok` with the number of tests that
  passed, or `Err` with the first failure, shrunk. `quickcheckWith` and
  `quickcheck` fail the current `@test` instead.

Differences from the crate:

- An error inside a test is not caught. Return `error` instead.
- A generated float's power of two is a whole number, as Idyll's `Std` has no
  `exp2`.
- A tuple's items are listed flat: Idyll's `(1, (2, 3))` is the same value as
  `(1, 2, 3)`.

## How it's made

`src/Arbitrary.idl` and `src/Tester.idl` are hand translations of the crate.
What the crate generates depends on random numbers that cannot be seeded, so
the tests compare what does not depend on them. **`src/Cases.idl`** is
generated test data:

- the shrink sequences of integers of every width, floats (including the edges
  where converting to an integer saturates), characters, vectors, strings,
  options, results and tuples;
- 600 runs of the crate's tester on chosen failing inputs, with what each
  failure was shrunk to.

`idyll test` checks the port against all 5,418 cases. Run
`scripts/generate.sh` to regenerate them; it needs a Rust toolchain.

## Licence

Dual-licensed under the [Unlicense](UNLICENSE) or [MIT](LICENSE-MIT), like the
crate. See [COPYRIGHT](COPYRIGHT).
