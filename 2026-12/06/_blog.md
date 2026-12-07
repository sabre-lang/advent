# 2026-12-06: Obscured Airfield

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

$ hyperfine "sabre run --cwd 2026-12/06"

> Benchmark 1: sabre run --cwd 2026-12/06
>   Time (mean ± σ):      15.7 ms ±   0.4 ms    [User: 10.8 ms, System: 6.7 ms]
>   Range (min … max):    14.8 ms …  17.2 ms    190 runs

$ /usr/bin/time -f "Peak RAM: %M KB" sabre run --cwd 2026-12/06

> Peak RAM: 15788 KB
```

> **Note:** Typical usage is around 1.6ms startup on my desktop above.

```shell
# CPU(s):   8
# Freq:     2.30 GHz
# Memory:   16 GB
# Type:     Laptop
# System:   MacOS (Tahoe 26.6.2)
# Model:    Intel(R) Core(TM) i9-9880H CPU

$ hyperfine "sabre run --cwd 2026-12/06"

> Benchmark 1: sabre run --cwd 2026-12/06
>   Time (mean ± σ):      41.3 ms ±   5.0 ms    [User: 32.2 ms, System: 10.1 ms]
>   Range (min … max):    36.1 ms …  76.2 ms    66 runs

$ /usr/bin/time -l sabre run --cwd 2026-12/06 2>&1 | awk '/peak memory footprint/ {printf "Peak RAM: %.0f KB\n", $1/1024}'

> Peak RAM: 5408 KB
```

> **Note:** Typical usage is around 10ms startup on my laptop above.

## Looking Ahead

Todo...

## Sabre Updates

Todo...
