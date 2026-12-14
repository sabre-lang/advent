# 2026-12-08: Word Pass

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

$ hyperfine "sabre run --cwd 2026-12/08"

> Benchmark 1: sabre run --cwd 2026-12/08
>   Time (mean ± σ):       5.6 ms ±   0.4 ms    [User: 2.6 ms, System: 4.4 ms]
>   Range (min … max):     5.1 ms …   9.7 ms    414 runs

$ /usr/bin/time -f "Peak RAM: %M KB" sabre run --cwd 2026-12/08

> Peak RAM: 12020 KB
```

> **Note:** Typical usage is around 1.6ms startup on my desktop above.

```shell
# CPU(s):   8
# Freq:     2.30 GHz
# Memory:   16 GB
# Type:     Laptop
# System:   MacOS (Tahoe 26.6.2)
# Model:    Intel(R) Core(TM) i9-9880H CPU

$ hyperfine "sabre run --cwd 2026-12/08"

> Benchmark 1: sabre run --cwd 2026-12/08
>   Time (mean ± σ):      19.5 ms ±   3.6 ms    [User: 11.3 ms, System: 8.6 ms]
>   Range (min … max):    15.0 ms …  56.4 ms    125 runs

$ /usr/bin/time -l sabre run --cwd 2026-12/08 2>&1 | awk '/peak memory footprint/ {printf "Peak RAM: %.0f KB\n", $1/1024}'

> Peak RAM: 2200 KB
```

> **Note:** Typical usage is around 10ms startup on my laptop above.

## Looking Ahead

Todo...

## Sabre Updates

Todo...
