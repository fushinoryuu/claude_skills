# QA Review Initial Review Comment Template

Use this template when posting the Jira comment for an `initial` mode review. Fill in every `{{ placeholder }}`, pick the correct verdict, and delete the unused verdict option before posting.

---

## Rules for initial review comments

1. **Never include an Actions section.** Initial review only reports gaps - it does not fix them.
2. **Never mention functional/integration tests.** These types of tests are evaluated in the final review only.
3. Keep each gap description to one sentence: what is untested and why it matters.
4. Use `**Section Name**` for bold headers. The comment is posted as Markdown, where a single `*` gives italics, not bold.
5. Use `✓`/`✗` for AC items, `✅`/`❌`/`⚠️` for the verdict line.
6. Do not include file line numbers - they change and go stale.
7. Do not include any code snippets in the comment.
8. Never wrap the comment, or any part of it, in a code fence, code block, `{code}`, `{noformat}` or panel. Jira renders those as a grey box instead of a normal comment.
9. Do not use Markdown tables. Use one line per item.
10. Never change Jira ticket status.
11. Keep the lines of one group on consecutive lines with no blank line between them: the title and the `PRs`, `Reviewed` and `Lenses` lines, the acceptance criteria, and the Gap (and Action) lines of one section. Leave one blank line between groups and sections. Jira shows a single line break as a line break but a blank line as extra space, so blank lines between every line make the comment look loose. Do not add trailing spaces or backslashes to force a break.
12. Aim for 750 words or fewer. Never drop a gap to reach that. If the comment is longer, shorten the Implementation summary and the wording of each Gap. If many gaps still keep it over, keep every gap and go over.
13. Write every file name, folder name, function or class name, command-line flag and configuration key in backticks, wherever it appears in the comment, not only on a Gap line. Markdown reads underscores and asterisks in plain text as formatting: `__tests__` outside backticks shows as bold "tests", and `__init__` as bold "init". A name in backticks is not a code snippet, so rule 7 does not apply to it.
14. Never use `✅` in the verdict while any acceptance criterion is `✗`. A criterion that a later PR is meant to deliver is a deferred criterion: mark it `✗` with "deferred to {{ PR or branch }}" (or "deferred to a later PR" when the text does not name one), and do not count it as a gap.

---

## Verdict decision guide

| Situation                                                                                                      | Verdict  |
| -------------------------------------------------------------------------------------------------------------- | -------- |
| AC met, tests complete, documentation correct, no other findings                                               | Option A |
| Any gap in: AC coverage, tests, interfaces and documentation, or other findings                                | Option B |
| No gap in this PR, and one or more criteria are deferred to a later PR (see Step 4 of `SKILL.md`)              | Option C |

If a gap exists, use Option B even when criteria are also deferred, and show the deferred criteria on their AC lines.

---

## Template

Post everything below this line as the comment body. It is Markdown comment text, not a code block.

**Initial QA Review - {{ JIRA TICKET }}**
PRs: {{ PR list, e.g. #123 #456}}
Reviewed: {{ YYYY-MM-DD }}
Lenses: {{ names of the lenses applied, or "core only" }}

---

**Verdict**

{{ OPTION A - No gaps found }}
✅ No gaps found. Ready for final QA review.

{{ OPTION B - Gaps found }}
❌ {{ N }} gap(s) found (see below). Sending back to dev.

{{ OPTION C - No gaps in this PR, criteria deferred to a later PR }}
⚠️ No gaps in this PR. {{ N }} criterion/criteria remain for a later PR. Not ready for final QA review.
Remaining before Done: {{ the deferred criteria, each with the PR or branch that delivers it when the text names one, or "a later PR" when it does not, e.g. "criterion 3 (reset the counts) in a later PR" }}.

---

**Acceptance Criteria**

{{ One line per AC item: }}
✓ {{ AC item text - met }}
✗ {{ AC item text - not met, with brief reason }}
✗ {{ AC item text - deferred to {{ later PR or branch, or "a later PR" }} }}

---

**Implementation**

{{ 2-4 sentence summary of what the PR(s) actually do. Write for a reader who has not seen the diff. Focus on the approach taken, not just what the ticket asked for. }}

---

**Tests**

{{ If no gaps: }}
No gaps found.

{{ If gaps found (one line per gap): }}
Gap: {{ Describe what is untested }} - `{{ file }}` - {{ Test that would close it }}.
{{ Repeat per gap }}

---

**Interfaces and Documentation**

{{ If the change touches no externally visible interface or user-facing behavior: }}
Not applicable - no interface or user-facing change.

{{ If no changes were needed and documentation is untouched: }}
No documentation changes required.

{{ If documentation was updated correctly by the dev: }}
Correct. Updated: {{ list files }}.

{{ If gaps found (one line per gap): }}
Gap: {{ What is missing or wrong in the documentation or contract }} - `{{ file }}` - {{ Change that would close it }}.
{{ Repeat per gap }}

---

**Other Findings**

{{ If no other findings: }}
None.

{{ If findings (one line per finding): }}
Gap: {{ Describe the implementation-level issue and why it matters }} - `{{ file }}` - {{ Change that would close it }}.
{{ Repeat per gap }}
