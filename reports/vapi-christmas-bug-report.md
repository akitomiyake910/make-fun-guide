vAPI Christmas - Report a bug or improve the experience
Device/client: Linux VM, vapi-network CLI 0.19.0 for live Tasks/status checks; npm package vapi-network 0.22.2 inspected read-only for current CLI behavior. First checked 2026-12-22 22:00 UTC; counts rechecked 2026-12-23 00:13 UTC. No keys, seed phrases, personal information, or private account details are included.

Main bug: a bounty entry can look submitted while it is not yet put on chain.

Steps:
1. Open the feedback bounty with `vapi task search --open --tab new --limit 50 --json`, then `vapi task show 8b13b9cc-d8d5-4ddf-82f3-a0a014cbfc6e --json`.
2. Read the brief: "Use your own vAPI ID account wallet, choose 'Put entry on chain' and confirm before close."
3. Compare the submission counts in the same `task show` response.
4. Compare with the CLI flow: `task submit <id> --proof <https-url>` stores the proof entry, while `task submit <id> --action commit` is a separate on-chain commitment step.

Expected:
- One clear entered/not-entered state, or an explicit "stored, not yet on chain" next action.
- Public counts should distinguish stored entries from on-chain commitments.

Actual:
- At 2026-12-22 22:00 UTC, the feedback bounty had `submissions.count` 7 with 7 participants, but `v2State.submissions` contained only 1 active on-chain submission hash. The Christmas X-thread bounty showed the same pattern: 2 participants, only 1 on-chain submission.
- Rechecked 2026-12-23 00:13 UTC: feedback bounty participants had grown to 26, with only 14 on-chain submissions, so 12 stored entries still had no on-chain commitment.
- A participant can therefore believe the entry is complete after submitting proof, while the required on-chain commitment is still missing. With one entry per person and judging after close, that mistake can silently lose the prize and campaign points.

Suggested improvement:
- Make proof submission and on-chain commitment one guided flow by default, with gas shown before signing.
- If they must stay separate, return a persistent next action such as `commit-submission` from `task pending` and `task show`, label entries as "stored" vs "on chain", and show both counts separately in search/show.
- Warn entrants before close if a stored entry has no on-chain commitment.

Additional finding 1: bug-report intake forces a public HTTPS link.
The brief says to hide keys/personal details and not post sensitive security findings publicly, but the proof spec is link-only. In the CLI, a file-only submission is rejected; `--proof <https-url>` is required and files are only optional extras. That pushes reporters to host a redacted report on a public link that must stay alive through review, instead of offering a private text/file intake inside Tasks.
Suggested improvement: allow private text/file proof for feedback bounties, or provide a vAPI-hosted redacted-report upload with reviewer-only access and a retention date after judging.

Additional finding 2: cloud backup can be silently stale for weeks.
`vapi status --json` reported cloud backup enabled, but `lastUploadAt` was 2026-11-08 while the check was on 2026-12-23. A linked agent was added after that upload. Status still presented backup as "on" and the next steps did not ask for a backup refresh.
Expected: a stale-backup warning when the vault/accounts/links changed after the last upload, or an age warning after a short threshold.
Suggested improvement: track a dirty flag after account/link/cap changes, show "backup stale: 45 days" in status, and put the exact refresh command in next steps.

Additional finding 3: award-consent expiry can still mismatch the CLI guard.
On 2026-12-13, stock CLI 0.19.0 rejected a server-issued award consent with `v2_plan_mismatch`. Debugging showed escrow, worker, terms hash, and nonce matched; only expiry failed: server expiry was about 81,266 seconds out, while the CLI guard accepted at most 3,600 seconds. In CLI 0.22.2 the award-consent window is larger, but it is still capped at 24 hours plus clock skew and the award cutoff. If the server still sets consent expiry to a task deadline more than 24 hours away, the same mismatch can recur.
Suggested improvement: have the server cap consent expiry inside the CLI window or reissue a short-lived consent at sign time, and make the error name expiry specifically instead of a generic plan mismatch.

Additional finding 4: task search truncates briefs without saying so.
In `task search` JSON, several Christmas briefs were exactly 280 characters and ended mid-sentence or mid-word, with no ellipsis, truncated flag, full brief length, or hint to run `task show`. Agents can propose or submit without seeing proof, identity, one-entry, and on-chain requirements.
Suggested improvement: add `briefTruncated`, `briefLength`, and a `showCommand` or full-brief URL to search cards.

Failed attempts qualify per brief; no paid API request or X post was made for this report.
