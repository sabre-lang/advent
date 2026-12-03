# Advent of Code in Sabre

This repository holds my attempts to various Advent of Code puzzles in the [Sabre](https://github.com/sabre-lang/sabre) programming language. The core goals of this is to showcase Sabre as a fully-fledged programming language, improve on the current language implementation and have fun over the holiday period. Since I hope to continue this as an ongoing tradition, this repository will also be separated by years going forward and I will keep notes of any dedicated articles posted for my attempted solutions.

- [AoC 2026](./2026-12/README.md)

> **Note:** Examples within the `YEAR-MONTH/DAY/data` directory are provided by Advent of Code. My exact input is currently ignored via a `.gitignore` entry.

## Getting Started

Sabre supports Windows (x64), Darwin (x64, Apple Silicon) and Linux (x64, arm64) and can be installed with the following scripts:

```shell
# With the installation script (recommended)
curl -fsSL https://sabre.rroessler.io/install.sh | bash

# Installation script for Windows users (recommended)
powershell -c "irm https://sabre.roessler.io/install.ps1 | iex"
```

## Executing Solutions

To execute a solution, the `--cwd` flag can be used to specify the desired solution crate:

```shell
# This will run the solutions for "2026-12-01"
sabre run --cwd 2026-12/01
```

> **Note:** Solution files are not committed to this repository!
