# 2026-12-01: Dusty Shed

Todo...

## Solution Steps

Todo...

## Runtime Statistics

Here are the statistics I was able to gather from running this solution on my desktop and laptop:

```shell
# CPU(s):   16
# Freq:     4.85 GHz
# Memory:   32GB
# Type:     Desktop
# System:   Linux (Ubuntu 26.04.1)
# Model:    AMD Ryzen 7 5800X 8-Core Processor

$ hyperfine "sabre run --cwd 2026-12/03"

> ???

$ /usr/bin/time -f "Peak RAM: %M KB" sabre run --cwd 2026-12/03

> Peak RAM: ??? KB
```

> **Note:** Typical usage is around 1.6ms startup on my desktop above.

```shell
# CPU(s):   8
# Freq:     2.30 GHz
# Memory:   16 GB
# Type:     Laptop
# System:   MacOS (Tahoe 26.6.2)
# Model:    Intel(R) Core(TM) i9-9880H CPU

$ hyperfine "sabre run --cwd 2026-12/03"

> Benchmark 1: sabre run --cwd 2026-12/03
>   Time (mean ± σ):     698.4 ms ±  40.4 ms    [User: 678.1 ms, System: 15.2 ms]
>   Range (min … max):   644.5 ms … 768.1 ms    10 runs

$ /usr/bin/time -l sabre run --cwd 2026-12/03 2>&1 | awk '/peak memory footprint/ {printf "Peak RAM: %.0f KB\n", $1/1024}'

> Peak RAM: 9132 KB
```

> **Note:** Typical usage is around 10ms startup on my laptop above.

## Looking Ahead

Todo...

## Sabre Updates

Here is the full list of changes I implemented for Sabre during this challenge:

- [56b7592](https://github.com/sabre-lang/sabre/commit/56b75920f0c807a60617eeb0afc1bd4ef62c3d19) &nbsp;&mdash;&nbsp; Added Split/Join and Sort Utilities
- [ea2e616](https://github.com/sabre-lang/sabre/commit/ea2e616da1f1c4c5045aba8932faa0cd822d79d0) &nbsp;&mdash;&nbsp; Added Dynamic Object Getters/Setters
- [1e8eab3](https://github.com/sabre-lang/sabre/commit/1e8eab3edcec33d82ac8764e0006f446344fd053) &nbsp;&mdash;&nbsp; Expose Runtime Metadata for Developers
