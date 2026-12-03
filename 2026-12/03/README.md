# 2026-12-03: Foggy Forest

Today's challenge was the first grid-based problem of the season. Part 1 proposed that given a 2-dimensional map of a forest that contains a trees and ground characters (eg: `#` and `.` respectively), what is the total count of grid-aligned squares. Following on from this, part 2 then explores also counting rotated squares.

So we could have the following maps (using alternative characters for clarity):

```text
1. ■□□□■    2. □□■□□
   □□□□□       □□□□□
   □□□□□       ■□□□■
   □□□□□       □□□□□
   ■□□□■       □□■□□
```

Where 1 has exactly one grid-aligned square, but 2 has exactly one diagonally-aligned square.

> **Note:** Although I knew this type of challenge was inevitable for an Advent of Code season, it really poked at my lack of grid-based problem solving.

## Solution Steps

Starting at our grid definition, I needed a compact representation for the trees that works in Sabre. I decided that I could go with the following constructed for a `Tree` object and use an encoded has of row/column coordinates to map to a 1-dimensional representation of our grid.

```sabre
//! @brief Encoded Tree Representation.
//! @brief a_r                      Row argument.
//! @brief a_c                      Column argument.
//! @brief rank                     Grid size rank.
class Tree(a_r: Number, a_c: Number, rank: Number) {
    //! Associated row of tree.
    public let rr: Number = a_r;

    //! Associated column of tree.
    public let cc: Number = a_c;

    //! A specialized key to improve lookups.
    public let hh: Number = a_r * rank + a_c;
};
```

Parsing our input then became a breeze, as we just want to fill our 1-dimensional mapping and keep track of the trees that we accumulated.

```sabre
// read the buffer and size of tree map
mut buffer = FS.read_file(input);
let rank = buffer.first_index_of(0x0A);

// compute a suitable hash-set of trees
let trees: List[Tree] = List.empty();
let mapping = List.filled(rank ** 2, False);

// convert our buffer into a set of coordinates
for (rr in Iterator.range(rank)) {
    // get the current line to check
    let line = buffer.slice(0, rank);

    // iterate over the line now
    for (bb, cc in line) {
        // ignore if not a valid tree
        if (bb != 35) continue;

        // construct a new tree instance
        let tree = Tree(rr, cc, rank);

        // update our cache of trees and hashes
        trees.push_back(tree);
        mapping.set(tree.hh, True);
    }

    // remove the current buffer now
    buffer = buffer.slice(rank + 1);
}
```

To actually determine grid-aligned or rotated squares, we needed to compare the vectors between potential grid points. Given any pair of trees, we can firstly determine the distance between each coordinate and use that to predicate the locations of the other two square points. To further improve the performance of this test, we only compare unique pairings of trees and avoid duplicates by only considering trees that are to the lower-right but not directly downward. For grid-aligned squares, we can then force a check that our side must extend in a straight direction.

```sabre
// compare every unique pair of trees
for (p1, ii in trees) {
    for (jj in Iterator.range(ii + 1, trees.size())) {
        // get secondary tree value and distances
        let p2 = trees.get(jj);
        let dr = p2.rr - p1.rr;
        let dc = p2.cc - p1.cc;

        // avoid duplicates, only consider lower-right (but not directly down)
        if (dr < 0 || dc <= 0) continue;

        // grid-aligned squares must have this side extend straight
        if (!diagonal && dr != 0) continue;

        // predict the remaining points needed
        let r3 = p1.rr + dc;
        let c3 = p1.cc - dr;
        let r4 = p2.rr + dc;
        let c4 = p2.cc - dr;

        // ignore if either exceeds maximum bounds
        if (r3 < 0 || r3 >= rank || c3 < 0 || c3 >= rank) continue;
        if (r4 < 0 || r4 >= rank || c4 < 0 || c4 >= rank) continue;

        // since valid positions, construct the hashes
        let h3 = r3 * rank + c3;
        let h4 = r4 * rank + c4;

        // check if these exist in our found trees
        if (mapping.get(h3) && mapping.get(h4)) count += 1;
    }
}
```

## Runtime Statistics

Here are the statistics for my desktop and laptop to run both solutions sequentially:

```shell
# CPU(s):   16
# Freq:     4.85 GHz
# Memory:   32GB
# Type:     Desktop
# System:   Linux (Ubuntu 26.04.1)
# Model:    AMD Ryzen 7 5800X 8-Core Processor

$ hyperfine "sabre run --cwd 2026-12/03"

> Benchmark 1: sabre run --cwd 2026-12/03
>   Time (mean ± σ):     331.2 ms ±   3.8 ms    [User: 317.9 ms, System: 15.4 ms]
>   Range (min … max):   327.2 ms … 341.0 ms    10 runs

$ /usr/bin/time -f "Peak RAM: %M KB" sabre run --cwd 2026-12/03

> Peak RAM: 18456 KB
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

After much tinkering to get the above solution, I think this is the best that I can get for Sabre for now. The core challenge I had during this was that there is currently very little support for vectors and matrices in Sabre. Although not impossible, my preference is to not implement these yet as part of the standard library. If there happens to be another grid-based challenge for the season (likely!), then I will take some time to implement some of these utilities just for the Advent of Code repository. So far on a few changes to the current rolling canary release, though I am thinking that having getters/setters for `Buffer` values or index-of methods for `String` values would greatly simplify some of the parsing logic that I have been using. Until tomorrow!

## Sabre Updates

Here is the full list of changes I implemented for Sabre during this challenge:

- [56b7592](https://github.com/sabre-lang/sabre/commit/56b75920f0c807a60617eeb0afc1bd4ef62c3d19) &nbsp;&mdash;&nbsp; Added Split/Join and Sort Utilities
- [ea2e616](https://github.com/sabre-lang/sabre/commit/ea2e616da1f1c4c5045aba8932faa0cd822d79d0) &nbsp;&mdash;&nbsp; Added Dynamic Object Getters/Setters
- [1e8eab3](https://github.com/sabre-lang/sabre/commit/1e8eab3edcec33d82ac8764e0006f446344fd053) &nbsp;&mdash;&nbsp; Expose Runtime Metadata for Developers
