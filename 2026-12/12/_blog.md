# 2026-12-12: Unfathomable Workshop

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

$ hyperfine "sabre run --cwd 2026-12/12"

> Benchmark 1: sabre run --cwd 2026-12/12
>   Time (mean ± σ):      2.289 s ±  0.045 s    [User: 2.251 s, System: 0.017 s]
>   Range (min … max):    2.230 s …  2.352 s    10 runs

$ /usr/bin/time -f "Peak RAM: %M KB" sabre run --cwd 2026-12/12

> Peak RAM: 37548 KB
```

> **Note:** Typical usage is around 1.6ms startup on my desktop above.

```shell
# CPU(s):   8
# Freq:     2.30 GHz
# Memory:   16 GB
# Type:     Laptop
# System:   MacOS (Tahoe 26.6.2)
# Model:    Intel(R) Core(TM) i9-9880H CPU

$ hyperfine "sabre run --cwd 2026-12/12"

> Benchmark 1: sabre run --cwd 2026-12/12
>   Time (mean ± σ):      5.768 s ±  0.112 s    [User: 5.675 s, System: 0.045 s]
>   Range (min … max):    5.603 s …  5.917 s    10 runs

$ /usr/bin/time -l sabre run --cwd 2026-12/12 2>&1 | awk '/peak memory footprint/ {printf "Peak RAM: %.0f KB\n", $1/1024}'

> Peak RAM: 26184 KB
```

> **Note:** Typical usage is around 10ms startup on my laptop above.

## Looking Ahead

Todo...

## Sabre Updates

Todo...
