PR: #36
Title: TC-21: Count cache hits and misses (part 1 of 2)
State: OPEN
Base branch: main
Head branch: tc-21-stats
Changed files: README.md, src/tinycache/cache.py, tests/test_cache.py

Body:
Part 1 of 2 for TC-21.

- `get` counts a hit or a miss.
- `stats()` returns `{"hits": n, "misses": n}`.
- README has a new Stats section.
- `reset_stats()` (criterion 3) is not in this PR. It comes in the next PR.

Tests cover the counts, the zero start and a stored `None`.
