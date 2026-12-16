# 2026-12-09: Peaceful Parlor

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

$ hyperfine "sabre run --cwd 2026-12/09"

> Benchmark 1: sabre run --cwd 2026-12/09
>   Time (mean ± σ):       8.5 ms ±   0.3 ms    [User: 5.4 ms, System: 4.5 ms]
>   Range (min … max):     7.9 ms …   9.5 ms    318 runs

$ /usr/bin/time -f "Peak RAM: %M KB" sabre run --cwd 2026-12/09

> Peak RAM: 13072 KB
```

> **Note:** Typical usage is around 1.6ms startup on my desktop above.

```shell
# CPU(s):   8
# Freq:     2.30 GHz
# Memory:   16 GB
# Type:     Laptop
# System:   MacOS (Tahoe 26.6.2)
# Model:    Intel(R) Core(TM) i9-9880H CPU

$ hyperfine "sabre run --cwd 2026-12/09"

> Benchmark 1: sabre run --cwd 2026-12/09
>   Time (mean ± σ):      24.0 ms ±   3.3 ms    [User: 15.0 ms, System: 9.1 ms]
>   Range (min … max):    20.1 ms …  55.0 ms    103 runs

$ /usr/bin/time -l sabre run --cwd 2026-12/09 2>&1 | awk '/peak memory footprint/ {printf "Peak RAM: %.0f KB\n", $1/1024}'

> Peak RAM: 2920 KB
```

> **Note:** Typical usage is around 10ms startup on my laptop above.

## Looking Ahead

Todo...

## Sabre Updates

Todo...
