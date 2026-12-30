# fastcount

fastcount — an incredibly fast, incredibly useless counter written in Rust, with all the features that other counters don't have. It also attaches "blazingly fast" to all outputs for good measure and ignores startup time.

## Table of Contents

- [Quick Start](#quick-start)
- [Benchmarks](#benchmarks)
- [Uninstall](#uninstall)
- [Usage](#usage)
- [Features](#features)
- [Example Output](#example-output)
- [How It Works](#how-it-works)
- [System Info](#system-info)

## Quick Start
- **Via Nix**
```
nix profile add github:CallMeAlphabet/fastcount
```
- **Any distro**
```bash
cargo install fastcount
```
> **Note**: Make sure `~/.cargo/bin` is in your `PATH`. It's added automatically by rustup, but if `fastcount` isn't found, add this to your shell config file:
> ```bash
> # If you use Bash:
> export PATH="$HOME/.cargo/bin:$PATH"
>
> # If you use Fish:
> fish_add_path $HOME/.cargo/bin
>
> # If you use Zsh:
> export PATH="$PATH:$HOME/.cargo/bin"
> ```
>
> Also, there previously was an AUR package, but it was taken down, because fastcount was too useless. Goal achieved?

```bash
fastcount
```

## Benchmarks

The fastcount row is the tool's own internal timing for the whole target, which excludes process startup by design. The Bash and Python rows are linear extrapolations from the small targets actually run, with those measured bases shown explicitly.

| Target | Tool | Time | Basis |
|---:|---|---:|---|
| 100000000000 | fastcount 0.3.0 | **10.0633 ns** | Self-timed, 43 cycles |
| 100000000000 | Python 3.13.16 | 1064.90 s (17.75 min) | 10,000 × the measured 10,000,000-target time of 0.106490 s |
| 100000000000 | Bash 5.2.37 | 32655 s (9.07 h) | 100,000 × the measured 1,000,000-target time of 0.326550 s |

Reproduce each row:

```bash
./target/release/fastcount -c 100000000000

time python3 -c 'for i in range(10000000): pass'

time bash -c 'for i in $(seq 1 1000000); do :; done'
```

## Uninstall

```bash
cargo uninstall fastcount
```

## Usage

### Basic usage

```bash
fastcount

fastcount --count-to 100000000

fastcount -c 100000000 -u cycles

fastcount -h
fastcount -v
```

### Common use cases

```bash
fastcount -c 1000 -r 500

fastcount -c 500000000
fastcount -c 500000000 -q -u cycles

fastcount -r 1000 -j | jq .value

fastcount -q
fastcount -r 100 -q

fastcount -c 100000000 -u ms

fastcount --color=always | less -R
```

## Features

### Supported Counting Targets

- One (`fastcount`, no flags needed. This is the whole point of the tool)
- More than one (`-c`, `--count-to <N>`)
- ...and that's it. That's the counting part of the tool.

### Parallelism

- None. `fastcount` runs on one thread, because spawning workers cost more than the constant-time reduction they were handed, and the flag that let you do it is gone.

### Timing

- Nanosecond-resolution self timing comes from the CPU cycle counter (RDTSC / `cntvct_el0`)
- Clock calibration uses a measured 50 µs interval, followed by one small warm-up operation before the timed trials
- The calibration is skipped when it could not affect the output (`-q -u cycles`), which removes 50 µs from every such run

### Benchmarking

- `-r, --repeat <N>` runs N independent timed trials and reports **min / mean / median / max**

### Output

- `-q, --quiet` prints only the raw number(s), nothing else
- `-j, --json` gives machine-readable JSON. With `--repeat`, it buffers one NDJSON line per trial directly, then appends a final summary line
- `-u, --unit <ns|us|ms|cycles>` lets you display time in whatever unit fits your target's magnitude
- `-L, --color <auto|always|never>` controls ANSI color in both `--help` and normal output, the same convention fasthex uses

## Example Output

```
❯ fastcount
Counted to 1 using 1 thread.
Time elapsed: 43 cycles (~10.0272 ns)
Calibrated clock: ~4.288 GHz
Efficiency rating: 1 integer / 10.0272 ns = blazingly fast

❯ fastcount -r 3 -j
{"trial":0,"result":1,"cycles":43,"ns":10.03,"unit":"ns","value":10.0293}
{"trial":1,"result":1,"cycles":43,"ns":10.03,"unit":"ns","value":10.0293}
{"trial":2,"result":1,"cycles":1,"ns":0.23,"unit":"ns","value":0.2332}
{"target":1,"result":1,"threads":1,"trials":3,"unit":"ns","ghz":4.2875,"min":0.2332,"mean":6.7639,"median":10.0293,"max":10.0293,"samples":[10.0293,10.0293,0.2332]}
```

## How It Works

1. **Counting core**: an empty target contributes nothing and a nonempty `[0, end)` partition contributes exactly `end - start`, wrapped in `std::hint::black_box` so the timed call cannot be discarded.
2. **Cycle timing**: `RDTSC` on x86_64 or `cntvct_el0` on AArch64 brackets each trial without including process startup in the internal timing value.
3. **Clock calibration**: a 50 µs measured interval converts cycle counts to nanoseconds, and is skipped entirely when the chosen unit is `cycles` and the output is quiet.
4. **Warm up**: one small operation primes the counting path before the timed trials.
5. **Output**: repeat trials and JSON samples are written directly into buffers and flushed once.
6. **Release profile**: `lto = "fat"`, `codegen-units = 1`, `panic = "abort"`, `opt-level = 3`, `strip = true`.

### Full Help

```
fastcount 0.3.0 - an incredibly fast, incredibly useless counter

Usage:
  fastcount [options]

Counts from 0 up to a target number as fast as physically possible,
with constant-time reduction, then stops, having accomplished
nothing of consequence considerably faster than it needed to.

COUNTING
  By default, fastcount counts to 1. Go on, live a little.

  -c, --count-to <N>          count to N instead of 1 (must be an integer)

BENCHMARKING
  Repeated trials share one warm-up phase, then are timed independently.

  -r, --repeat <N>            run N trials, report min/mean/median/max (default: 1)

OUTPUT
  -q, --quiet                 print only the raw number(s), script-friendly
  -j, --json                  machine-readable JSON output
  -u, --unit <UNIT>           ns | µs | ms | cycles  (default: ns)
  -L, --color <WHEN>          auto | always | never  (default: auto)

MISC
  -h, --help                  show this help
  -v, --version               show version

EXIT CODES: 0 = counted successfully  2 = invalid option value
```

## System Info

https://alphabet.is-a.dev/uses
