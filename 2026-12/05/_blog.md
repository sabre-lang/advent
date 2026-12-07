# 2026-12-05: Rhythmic Factory

Todo...

## Solution Steps

Todo...

## Runtime Statistics

Here are the statistics for my desktop and laptop to run both solutions sequentially:

```shell
# CPU(s):   16
# Freq:     4.85 GHz
# Memory:   32GB
# Type:     Desktop
# System:   Linux (Ubuntu 26.04.1)
# Model:    AMD Ryzen 7 5800X 8-Core Processor

$ hyperfine "sabre run --cwd 2026-12/05"

> Benchmark 1: sabre run --cwd 2026-12/05
>   Time (mean ± σ):      41.0 ms ±   1.9 ms    [User: 36.5 ms, System: 6.1 ms]
>   Range (min … max):    39.4 ms …  50.9 ms    58 runs

$ /usr/bin/time -f "Peak RAM: %M KB" sabre run --cwd 2026-12/05

> Peak RAM: 12008 KB
```

> **Note:** Typical usage is around 1.6ms startup on my desktop above.

```shell
# CPU(s):   8
# Freq:     2.30 GHz
# Memory:   16 GB
# Type:     Laptop
# System:   MacOS (Tahoe 26.6.2)
# Model:    Intel(R) Core(TM) i9-9880H CPU

$ hyperfine "sabre run --cwd 2026-12/05"

> Benchmark 1: sabre run --cwd 2026-12/05
>   Time (mean ± σ):      86.1 ms ±   9.0 ms    [User: 76.4 ms, System: 9.3 ms]
>   Range (min … max):    78.2 ms … 121.8 ms    33 runs

$ /usr/bin/time -l sabre run --cwd 2026-12/05 2>&1 | awk '/peak memory footprint/ {printf "Peak RAM: %.0f KB\n", $1/1024}'

> Peak RAM: 3732 KB
```

> **Note:** Typical usage is around 10ms startup on my laptop above.

## Looking Ahead

Todo...

## Sabre Updates

Todo...
