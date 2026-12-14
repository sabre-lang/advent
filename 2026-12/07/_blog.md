# 2026-12-07: Lava Flows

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

$ hyperfine "sabre run --cwd 2026-12/07"

> Benchmark 1: sabre run --cwd 2026-12/07
>   Time (mean ± σ):     212.1 ms ±   3.1 ms    [User: 198.9 ms, System: 15.3 ms]
>   Range (min … max):   207.7 ms … 217.4 ms    13 runs

$ /usr/bin/time -f "Peak RAM: %M KB" sabre run --cwd 2026-12/07

> Peak RAM: 27976 KB
```

> **Note:** Typical usage is around 1.6ms startup on my desktop above.

```shell
# CPU(s):   8
# Freq:     2.30 GHz
# Memory:   16 GB
# Type:     Laptop
# System:   MacOS (Tahoe 26.6.2)
# Model:    Intel(R) Core(TM) i9-9880H CPU

$ hyperfine "sabre run --cwd 2026-12/07"

> Benchmark 1: sabre run --cwd 2026-12/07
>   Time (mean ± σ):     448.1 ms ±  23.8 ms    [User: 428.8 ms, System: 17.4 ms]
>   Range (min … max):   419.6 ms … 487.7 ms    10 runs

$ /usr/bin/time -l sabre run --cwd 2026-12/07 2>&1 | awk '/peak memory footprint/ {printf "Peak RAM: %.0f KB\n", $1/1024}'

> Peak RAM: 16644 KB
```

> **Note:** Typical usage is around 10ms startup on my laptop above.

## Looking Ahead

Todo...

## Sabre Updates

Todo...
