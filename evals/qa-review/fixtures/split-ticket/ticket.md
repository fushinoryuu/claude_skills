Key: TC-21
Type: Story
Status: In QA
Summary: Count cache hits and misses

Description:
Callers cannot tell whether the cache helps. Count the reads that find an entry (hits) and the reads that do not (misses), and let callers read the counts and reset them.

This work ships in two PRs. The first adds the counters and `stats()`. The second adds `reset_stats()`.

Acceptance criteria:
1. `get` counts a hit when it finds an entry and a miss when it does not.
2. `stats()` returns the counts as a dict with the keys `hits` and `misses`.
3. `reset_stats()` sets both counts back to zero.

Linked issues: none

Comments:
- Dev (2026-03-24): PR 36 is part 1 of 2 and is up for QA. Criterion 3 comes in the next PR.
