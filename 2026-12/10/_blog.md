# 2026-12-10: Icy Expanse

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

$ hyperfine "sabre run --cwd 2026-12/10"

> Benchmark 1: sabre run --cwd 2026-12/10
>   Time (mean ± σ):      2.146 s ±  0.286 s    [User: 2.104 s, System: 0.049 s]
>   Range (min … max):    1.600 s …  2.317 s    10 runs

$ /usr/bin/time -f "Peak RAM: %M KB" sabre run --cwd 2026-12/10

> Peak RAM: 67080 KB
```

> **Note:** Typical usage is around 1.6ms startup on my desktop above.

```shell
# CPU(s):   8
# Freq:     2.30 GHz
# Memory:   16 GB
# Type:     Laptop
# System:   MacOS (Tahoe 26.6.2)
# Model:    Intel(R) Core(TM) i9-9880H CPU

$ hyperfine "sabre run --cwd 2026-12/10"

> Benchmark 1: sabre run --cwd 2026-12/10
>   Time (mean ± σ):      5.071 s ±  0.605 s    [User: 4.953 s, System: 0.087 s]
>   Range (min … max):    3.721 s …  5.533 s    10 runs

$ /usr/bin/time -l sabre run --cwd 2026-12/10 2>&1 | awk '/peak memory footprint/ {printf "Peak RAM: %.0f KB\n", $1/1024}'

> Peak RAM: 56944 KB
```

> **Note:** Typical usage is around 10ms startup on my laptop above.

## Looking Ahead

Todo...

## Sabre Updates

Todo...
