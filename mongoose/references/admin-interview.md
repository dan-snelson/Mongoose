# Mac Admin Interview

Use at SKILL.md Step 9, after a full or preliminary report and its citation check, to learn what the evidence cannot show.

## When

- Run it after the report is written and its [Citation Check](report-gbu.md#citation-check) passes, and before the redaction prompt (SKILL.md Step 10).
- Full and preliminary audits only. Never interview for an MDM health summary.
- Open with one line that says why you are asking, and that the Mac Admin can decline or stop at any point. A decline skips to Step 10 and leaves the report unchanged.
- Interview once per report per session. Never interview again for the same report.
- In a plan or read-only session, ask the questions but defer the report edits, per [Evidence Safety](evidence-safety.md#plan-or-read-only-session).

## What To Ask

Ask only a question whose answer changes a finding's tag, its priority or its remediation. Never ask what the evidence already answers. If no candidate qualifies, skip the interview and say so in one line.

Candidate sources:

- Ownership of each script and policy in the report.
- Intent behind console settings the report marked unverified.
- Test or tester activity inside the evidence window.
- Reach of an exposure: one Mac, a pilot group or the whole fleet.
- Which data classes matter, for exposure findings.
- Changes made since collection.
- Intent behind security-relevant settings, such as Remote Login, admin rights or deferrals.

When a baseline or prior report's Mac Admin context already answers a question, confirm it still holds rather than asking it again. See [Environment Baseline](environment-baseline.md#use-the-baseline) and [Re-Audit Delta](re-audit-delta.md#2-re-test-do-not-copy).

## How To Ask

- Ask one to four questions per round, in at most two rounds.
- Make each question stand alone: the finding ID, the observed fact and its `file:Lnn` citation.
- Offer two to four options, each stating what it changes in the report, plus "Undecided" where it fits. Put the recommended option first and mark it "(Recommended)".
- Use the host's structured question tool when it has one, for example Claude Code's AskUserQuestion. Otherwise, ask numbered questions in chat. Never treat one host's tool as the only path.
- Never ask for secrets, passwords, tokens, webhook URLs or real identifiers. If an answer contains one, never repeat it or write it; use the placeholders in [Evidence Safety](evidence-safety.md#placeholders).

Example:

```markdown
B2 (`<prefix>-jamf.log:L<n>`): <policy-name> runs <script-name> at every recurring check-in. Is that trigger intended?

1. Not intended (Recommended): B2 stays; its next step becomes a direct fix.
2. Intended: tag B2 Admin: by design; move its next step to P3.
3. Already changed: tag B2 Admin: already changed (<YYYY-MM-DD>); re-test on the next capture.
4. Undecided: no change.
```

## What Answers Do

- An answer is a Mac Admin statement, a separate evidence class. It is not log evidence: never an Obs, and never cited as `file:Lnn`.
- Never reclassify, suppress or downgrade a finding because of an answer. An Ugly finding stays Ugly, as in [Environment Baseline](environment-baseline.md#labels-and-classes).
- Tag the finding instead, with exactly one of:
  - **Admin: by design**
  - **Admin: accepted**
  - **Admin: intended**
  - **Admin: already changed (<YYYY-MM-DD>)**
  - **Admin: tester activity**
- Show the tag on the finding's heading line, or as its own bullet that points to Mac Admin context.
- Re-rank Recommended next steps. Drop or move items tagged by design or accepted. When the Mac Admin owns the component, reframe a handoff to the owning team as a direct fix. It stays a recommendation; never apply it (SKILL.md Core Invariants).
- The executive summary leads with untagged Bad and Ugly findings. With a baseline set, untagged Off-baseline findings come first.
- An "already changed" answer is a claim, not a verified fix. Say so, and add it as a re-test item.

## Where Answers Go

- Add a `## Mac Admin context` section after Limitations and before Recommended next steps, per [Report GBU](report-gbu.md#order):

  ```markdown
  ## Mac Admin context

  | Asked | Finding | Question | Answer (sanitized) | Effect on report |
  |---|---|---|---|---|
  | <YYYY-MM-DD> | `<finding-id>` | <question> | <sanitized answer> | <tag added; next step moved or reframed> |
  ```

- Edit the same report in place, then run the [Citation Check](report-gbu.md#citation-check) again.
- If the Mac Admin declines, or no question qualifies, omit the section. Never leave an empty one.
- If the report is later set as the environment baseline, its Mac Admin context travels with it.
- Answers are specific to one environment. Never fold them into the skill ([Post-Chat Refine](post-chat-refine.md)).
