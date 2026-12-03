# 2026-12-02: Fulminating Farmland

Today's challenge involves a robot that moves along a series of ordered waypoints based on a given input program. The challenge started off simply with an example program `obbvb` input:

```shell
roygbvroygbvroygbvroygbvroygbvroygbvroygbvroygbv
^ initial robot position

roygbvroygbvroygbvroygbvroygbvroygbvroygbvroygbv
 ^ robot travels distance 1 to next orange waypoint

roygbvroygbvroygbvroygbvroygbvroygbvroygbvroygbv
    ^ robot travels distance 3 to next blue waypoint

roygbvroygbvroygbvroygbvroygbvroygbvroygbvroygbv
          ^ robot travels distance 6 to next blue waypoint

roygbvroygbvroygbvroygbvroygbvroygbvroygbvroygbv
           ^ robot travels distance 1 to next violet waypoint

roygbvroygbvroygbvroygbvroygbvroygbvroygbvroygbv
                ^ robot travels distance 5 to next blue waypoint
```

> **Note:** The waypoints can be considered an infinite sequence of `roygbv` segments.

The initial goal was to determine how far a program input would cause the robot to travel, given that it starts on a red waypoint. The second part of the solution then asked for the furthest distance the program could go if arranged in an optimal format.

## Solution Steps

Part 1 was relatively quick to solve, where I needed to loop over the infinite waypoints until the program runs out. One edge case to account for was that if the program started with red then it needed to be skipped. This all resulted in a function that travels the the program, incrementing the count for each waypoint passed:

```sabre
//! @brief Determines the maximum length a program will travel.
//! @param program                      Robot program.
export let travel = fn (mut program: String): Number {
    // stop early for empty inputs or if we start with a "red" waypoint
    if (program.empty()) return 0;

    // prepare the waypoints text to be used
    let waypoints = "roygbv";

    // prepare a counter for total result
    mut count = -1;

    // we need to get our index based on a module
    let modulo = waypoints.size();

    // move one count if we start with a "red" waypoint
    if (program.at(0) == "r") count += 1;

    // iterate over the waypoints whilst we have them
    loop (program.size()) {
        // prepare the current waypoint to count
        let waypoint = waypoints.at((count += 1) % modulo);

        // remove the leading program character now
        if (waypoint == program.at(0)) program = program.slice(1);
    }

    // and finally return the resulting count
    return count;
};
```

Whilst implementing this solution, I ran into two minor bugs with the Sabre runtime which I have noted below. To simplify the process of debugging, I also prepared some basic tests to compare my solutions with the given examples for the challenge.

Part 2 came with considerable more trouble. Since Sabre still does not yet have access to any sorting algorithms (on the cards to be added with these challenges), I needed to find an alternative solution to determining the maximum distance an optimal version of a program could go.

Looking at the problem from a different angle, I started by preparing an optimally ordered set of waypoints:

```sabre
// This is the optimally ordered set of waypoints from "roygbv" sequencing.
let waypoints = ["r", "v", "b", "g", "y", "o"];
```

The reasoning behind this ordering is that the transition between each waypoint is maximized. Jumping from the same waypoint will always be most optimal with a distance of 6, and the above ordering ensuring a consistent transition between each waypoint of 5. We can see this in practice with some example programs:

- An optimal program `rrvvbbggyyoo` would give a distance of 6 for each jump to the same waypoint, then a distance of 5 for each transitional jump between waypoints.
- The program `vrvbvg` which would be optimally ordered as `rvvvbg` has a distance of 6 for red and consecutive waypoints, and a distance of 5 for each transitional jump between waypoints.
- The program `boy` which would be optimally ordered as `byo` has a distance of 4 to the initial blue waypoint, then 4 to the yellow waypoint and 5 to the final orange waypoint.
- An optimal program `bbg` would give an initial distance of 4 to the initial blue waypoint, 6 to get the second and 5 to get the final yellow waypoint.

What I noticed with these examples was that we have a theoretical _maximum_ value where each consecutive waypoint gives a distance of 6, that then has some penalty for each transitional jump between waypoints.

So instead of sorting our input program, we could instead multiple the size of our program with the maximum distance possible of 6 and subtract some arbitrary penalty based on our transitions.

```sabre
let maximum = program.size() * 6;
return maximum - ???; // Unknown
```

My first idea was to pre-calculate each of the potential penalties based on the binary representation of the counts we found. Since we only have 6 potential counts, this means we have `0b111111` or 63 possible transitional penalties from the maximum possible score.

```sabre
// Some pre-calculated lookup table for transition penalties.
let penalties: List[Number] = [...];

// Prepare a set of counts for our optimal waypoints.
let counts = List.filled(waypoints.size(), 0);

// Actually count each of the characters we are given.
for (ch in program) {
    let index = waypoints.first_index_of(ch);
    counts.set(index, counts.get(index) + 1);
}

// Convert this to a binary format for a lookup table.
let binary = counts.fold(0, fn (acc: Number, count: Number): Number {
    return (acc << 1) | (count ? 1 : 0);
});

// Search up result in O(1) complexity.
return program.size() * 6 - penalties.get(binary);
```

This issue with this solution ended up being how to pre-calculate the penalties. Although not complicated to do, I felt as though I was missing a piece to the puzzle to solve this quicker. That was when as I was determining suitable penalties I found the key. Looking at some potential penalties we get an interesting property:

- `0b100000` gives us a penalty of 0.
- `0b111111` gives us a penalty of 5. One for each item after red.
- `0b100001` gives us a penalty of 5. One for each item, regardless of holes.
- `0b100110` gives us a penalty of 4. One for each item until yellow.
- `0b101000` gives us a penalty of 2. One for each item until blue.
- `0b000110` gives us a penalty of 4. One for each item until yellow, regardless of missing leading waypoints.

What I noticed was that our penalty is proportional to the last index of a non-zero count. This means we could convert our counts to a non-zero check and find the last index or our optimal waypoints to determine the correct penalty.

```sabre
//! @brief Determines the furthest a program could travel if
//! it is in the optimal ordered sequence of "rvbgyo".
//! @param program                      Robot program.
export let arrange = fn (program: String): Number {
    // prepare an optimal ordering of waypoints
    let waypoints = ["r", "v", "b", "g", "y", "o"];

    // prepare an array of whether we saw a waypoint
    let seen = List.filled(waypoints.size(), False);

    // iterate over each character in our list now
    for (ch in program) seen.set(waypoints.first_index_of(ch), True);

    // prepare an initial maximum count available
    let maximum = program.size() * 6;

    // our penalty is the index of the last non-zero count
    let penalty = seen.last_index_of(True);

    // subtract penalty from maximum possible counts
    return maximum - penalty;
};
```

This ended up being a rather clean solution for determining the furthest possible distance a robot program could travel if in an optimal ordering without sorting or a pre-calculated lookup table for penalties.

## Runtime Statistics

Here are the statistics I was able to gather from running this solution on my desktop and laptop:

```shell
# CPU(s):   16
# Freq:     4.85 GHz
# Memory:   32GB
# Type:     Desktop
# System:   Linux (Ubuntu 26.04.1)
# Model:    AMD Ryzen 7 5800X 8-Core Processor

$ hyperfine "sabre run --cwd 2026-12/02"

> Benchmark 1: sabre run --cwd 2026-12/02
>   Time (mean ± σ):       6.5 ms ±   0.3 ms    [User: 3.3 ms, System: 4.4 ms]
>   Range (min … max):     6.0 ms …  10.3 ms    412 runs

$ /usr/bin/time -f "Peak RAM: %M KB" sabre run --cwd 2026-12/02

> Peak RAM: 12344 KB
```

> **Note:** Typical usage is around 1.6ms startup on my desktop above.

```shell
# CPU(s):   8
# Freq:     2.30 GHz
# Memory:   16 GB
# Type:     Laptop
# System:   MacOS (Tahoe 26.6.2)
# Model:    Intel(R) Core(TM) i9-9880H CPU

$ hyperfine "sabre run --cwd 2026-12/02"

> Benchmark 1: sabre run --cwd 2026-12/02
>   Time (mean ± σ):      21.5 ms ±   0.3 ms    [User: 13.8 ms, System: 8.2 ms]
>   Range (min … max):    20.8 ms …  22.1 ms    110 runs

$ /usr/bin/time -l sabre run --cwd 2026-12/02 2>&1 | awk '/peak memory footprint/ {printf "Peak RAM: %.0f KB\n", $1/1024}'

> Peak RAM: 2736 KB
```

## Looking Ahead

Today was definitely a challenge, taking up much more of my time than it should have. However, it helped me iron out some further wrinkles that I found whilst also giving me a great way to look for a relatively optimal solution different from others that I have since seen for this day. Makes me excited for future challenges to come!

## Sabre Updates

Here is the full list of changes I implemented for Sabre during this challenge:

- [44d808a](https://github.com/sabre-lang/sabre/commit/44d808af100cf8326c068f0f817f02e146657333) &nbsp;&mdash;&nbsp; Allow Getting 'Env.cwd()'
- [1da3532](https://github.com/sabre-lang/sabre/commit/1da3532e466bc363b113b15c1fb5d8ebbf53e864) &nbsp;&mdash;&nbsp; Allow Designating CWD for Commands
- [8212d46](https://github.com/sabre-lang/sabre/commit/8212d46380311d7a5fc322e4b353bdccd6daa18b) &nbsp;&mdash;&nbsp; Fix Invalid String Emptiness Type
- [48adde1](https://github.com/sabre-lang/sabre/commit/48adde1182886c8adcb578b9be2d047949b3a0e1) &nbsp;&mdash;&nbsp; FIx Inverted Boolean Logic for Bytecode
