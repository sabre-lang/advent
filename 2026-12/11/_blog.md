# 2026-12-11: Sprawling Warehouse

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

$ hyperfine "sabre run --cwd 2026-12/11"

> Benchmark 1: sabre run --cwd 2026-12/11
>   Time (mean ± σ):      29.1 ms ±   0.8 ms    [User: 22.0 ms, System: 8.7 ms]
>   Range (min … max):    28.2 ms …  32.3 ms    103 runs

$ /usr/bin/time -f "Peak RAM: %M KB" sabre run --cwd 2026-12/11

> Peak RAM: 17984 KB
```

> **Note:** Typical usage is around 1.6ms startup on my desktop above.

```shell
# CPU(s):   8
# Freq:     2.30 GHz
# Memory:   16 GB
# Type:     Laptop
# System:   MacOS (Tahoe 26.6.2)
# Model:    Intel(R) Core(TM) i9-9880H CPU

$ hyperfine "sabre run --cwd 2026-12/11"

> Benchmark 1: sabre run --cwd 2026-12/11
>   Time (mean ± σ):      69.0 ms ±   7.3 ms    [User: 57.4 ms, System: 10.8 ms]
>   Range (min … max):    62.4 ms … 100.2 ms    41 runs

$ /usr/bin/time -l sabre run --cwd 2026-12/11 2>&1 | awk '/peak memory footprint/ {printf "Peak RAM: %.0f KB\n", $1/1024}'

> Peak RAM: 7452 KB
```

> **Note:** Typical usage is around 10ms startup on my laptop above.

## Looking Ahead

Todo...

## Sabre Updates

Todo...
