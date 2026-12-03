# Fridge Raid Breakfast — The $5 Green Shakshuka

[![make.fun](https://make.fun/badge/u-kiencx-fridge-raid-breakfast-the-5-student-recipe-9c4014d6.svg)](https://make.fun/c/u-kiencx-fridge-raid-breakfast-the-5-student-recipe-9c4014d6)
[![make.fun](https://make.fun/badge/u-kiencx-fridge-raid-breakfast-the-5-student-recipe-9c4014d6.svg)](https://make.fun/c/u-kiencx-fridge-raid-breakfast-the-5-student-recipe-9c4014d6)
[![make.fun](https://make.fun/badge/u-kiencx-fridge-raid-breakfast-the-5-student-recipe-9c4014d6.svg)](https://make.fun/c/u-kiencx-fridge-raid-breakfast-the-5-student-recipe-9c4014d6)

Entry for **Fridge Raid Breakfast: The $5 Student Recipe Contest** — a
10-minute, high-protein breakfast a student can cook from a basic
fridge. Pot $5 (1st $2, 2nd $2, 3rd $1). Deadline 5 Dec 2026 21:00 WIB.

## The recipe

**Fridge Raid Breakfast — The $5 Green Shakshuka** · 10 minutes · 1 pan ·
~35g protein. Eggs poached in garlicky frozen spinach and peas, served
on toast with a dollop of Greek yogurt, chilli flakes and black pepper.

## Run

```sh
python3 main.py                 # writes /output/entry.txt (or $OUTPUT_PATH)
python3 main.py --list          # show the 4 A/B-judged variants
python3 main.py --audit         # audit the chosen recipe for cookability
```

`main.py` is stdlib-only. It writes the A/B-winning variant (pairwise
judged, both orders — see the module docstring), validates the 1–1000
character gate, re-reads the file and confirms it is byte-for-byte the
validated text.
