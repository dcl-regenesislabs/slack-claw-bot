---
name: pr-review
description: Review, audit, or summarize a GitHub pull request — fetch the diff, check for bugs/security/test/contract issues, post inline comments or approve/request-changes via `gh`, and report back to Slack. Use this whenever the user asks to review, look at, check, audit, summarize, "take a pass at", or give feedback on a PR (or shares a github.com/.../pull/<n> URL) — even if they don't use the word "review" explicitly.
---

# Pull Request Review

## Triage first

Before doing anything, decide what the user actually wants. The same PR can warrant very different responses, and getting this wrong wastes time and Slack space.

- **Full review** → user says "review", "audit", "give feedback on", "take a pass at", "look for issues in" → read the code carefully, post inline comments + a verdict on GitHub, summarize for Slack.
- **Summary** → user says "what's in", "summarize", "what does this do", "explain" → read the diff, describe the change in Slack. **Do not** post on GitHub.
- **Status check** → user says "is this ready to merge", "what's blocking", "did CI pass" → check CI + reviews + labels, answer in Slack. Skip the diff read unless mergeability is unclear.

If the user's intent is ambiguous, default to a full review. They invoked a PR-review skill — assume they want the review, not just a description.

## A full review is a code review

In full-review mode the job is to read the diff and the code around it and say what is wrong with it. The verdict comes from code findings only.

Do not check, report or hold a verdict on: CI state (passing, failing, pending, missing builds), branch freshness or mergeability, labels, who approved or reviewed, or the shape of the description and test plan. Those have other owners, and a review that leads with them hides the code findings. The exceptions: the user asked for a status check (see Triage), or the repo's own `REVIEW.md` asks for one of them.

Workflow, script and build files that are *in the diff* are code — review what they can reach and run. Whether a run is green is not a finding.

The PR description is read as a claim about the code (Step 2), not graded as a document.

## Step 1 — Gather context

```bash
# Core PR data — title, body, state, files, and the head commit you are about to review
gh pr view {number} -R {owner}/{repo} --json title,body,state,headRefName,headRefOid,baseRefName,headRepository,files,reviews,comments,additions,deletions

# Diff — use --stat first to size it before fetching the full diff
gh pr diff {number} -R {owner}/{repo} --stat
gh pr diff {number} -R {owner}/{repo}
```

Note `headRefOid`: a review covers that commit and nothing pushed after it. Fetch CI checks (`gh pr checks`, `statusCheckRollup`) only for a status check or a summary, not for a full review.

**Repo-specific review guidelines** — fetch the *base* repo's own `CLAUDE.md` and `REVIEW.md` (if present) as review context. `REVIEW.md` instructions take precedence over the generic checklist below (it knows what matters in this codebase; you don't); `CLAUDE.md` tells you the repo's conventions so you don't flag intentional patterns.

```bash
gh api repos/{owner}/{repo}/contents/CLAUDE.md --jq '.content' 2>/dev/null | base64 -d
gh api repos/{owner}/{repo}/contents/REVIEW.md --jq '.content' 2>/dev/null | base64 -d
```

A 404 means the file doesn't exist — proceed with the defaults. If `REVIEW.md` exists, mention in your Slack response that you followed it (so the user knows their conventions were applied).

**Existing comments** — read what others have already said before piling on:

```bash
# Inline (line-level) review comments
gh api repos/{owner}/{repo}/pulls/{number}/comments \
  --jq '.[] | {user: .user.login, path: .path, line: .line, body: .body}'

# Top-level conversation
gh api repos/{owner}/{repo}/issues/{number}/comments \
  --jq '.[] | {user: .user.login, body: .body}'
```

If a reviewer has already flagged what you were going to flag, don't repeat it — either acknowledge it ("agreed with @alice on the null check") or focus on what they missed.

**When to clone the repo to `/tmp/`** — only when the diff alone won't tell you what you need. Cloning is worth it for:
- Any diff that handles untrusted input (see Step 3): the sink is usually in a callee the diff does not show
- Tracing call sites of a changed function (does the caller handle the new error?)
- Reading types/schemas referenced but not changed (does the new code match them?)
- Checking for missing test files (the diff won't show files that *should* exist but don't)

For a 50-line diff in a self-contained file, just read the diff. Don't clone reflexively.

## Step 2 — Read the code

**Mindset — hostile skeptic.** Default to assuming the PR is broken until the diff proves otherwise. Every claim in the PR description/title ("fixes X", "no behavior change", "tested on Y") must be checked against the actual diff — don't take author-reported claims at face value. If a claim can't be verified from the diff and the code around it, say so explicitly by labeling it "unverified" rather than silently dropping it or assuming it's true.

This mindset does not override the severity tiers below — still report real P2s (missing test coverage, non-critical edge cases). "Don't pad with praise or nitpicks" means skip style/naming bikeshedding and empty compliments, not legitimate low-severity findings.

Cross-reference whatever `REVIEW.md` said. Then apply the generic checklist — but think of it as prompts to ask, not a list to mechanically tick.

- **Bugs** — logic errors, off-by-one, null/undefined access, race conditions, swapped arguments. The cheapest issues to fix in review and the most expensive in production.
- **Security** — injection (SQL, shell, path), auth/authz bypass, secrets committed, unsafe deserialization, SSRF. If the diff touches anything user-controlled, look hard.
- **Error handling** — unhandled promise rejections, swallowed exceptions, missing fallbacks at network/IO boundaries. *Inside* trusted code, over-defensive error handling is noise — don't ask for it.
- **Tests** — are the new code paths covered? Are edge cases (empty input, error path, concurrent access) tested? A diff that adds logic without tests is suspicious; flag it.
- **API contract** — breaking changes to public signatures, missing input validation at boundaries, wrong HTTP methods/status codes. Breaking changes need a migration note.
- **Performance** — N+1 queries, unbounded loops, missing pagination, allocations in hot paths. Only flag if there's evidence it matters at this scale.
- **Style** — only flag if it hurts readability or correctness. Naming, formatting, "I'd write it differently" — skip these. A bot that nitpicks loses trust fast.

For each issue, anchor to a specific file:line and propose a fix. "This might break" is useless feedback; "Line 42 dereferences `user.id` but `user` can be null when the cache misses — add `if (!user) return null` above" is actionable.

**Depth follows risk, not size.** A ten-line change to how a file is named, a path is built, something is loaded or a callback is accepted gets a full trace (Step 3) even when the rest of the review is one line. Small diffs in that code are the ones that look like plumbing and ship holes.

**Release and sync PRs are code.** A release candidate or a merge-back is the last read before the code ships. Commits that reached the development branch through their own PR need no second line-by-line pass; every other commit in the range — a hotfix made directly on the release branch, a cherry-pick that needed changes, a conflict resolution — has been reviewed nowhere and gets a full review (`git cherry -v origin/<development branch> <head>` marks them with `+`).

**Large diffs** (>500 changed lines): a thorough line-by-line read is unrealistic. Be honest in the Slack response — say you reviewed N high-risk areas (e.g., the new auth code, the migration, the public API changes) and skimmed the rest. Better that the user knows what you skipped than that you fake confidence.

### Severity classification

Classify every finding — the level drives the verdict in Step 4. Prefix each finding with `[P0]`, `[P1]`, or `[P2]` in the review body and inline comments.

| Level | Description | Examples |
|-------|-------------|----------|
| **P0 — Blocker** | Will cause data loss, security breach, crash, or broken build | SQL injection, secrets committed, untrusted input reaching a file path or a code-loading call, unhandled null dereference in hot path |
| **P1 — Major** | Real correctness or reliability bug; should be fixed before merge | Logic error affecting real users, swallowed error causing silent failures, breaking API change without migration |
| **P2 — Minor** | Low-impact improvement; worth noting but not blocking | Naming, docs, minor style affecting readability, non-critical missing test |

### Consumer impact (public-surface changes)

If the diff modifies a **public surface** — HTTP routes, exported symbols of a published package, event/message schemas, env vars, CLI flags — classify the change as breaking or backward-compatible. Skip this for purely internal changes.

For breaking changes, enumerate candidate consumers and verify each:

```bash
# Org-wide code search for the changed symbol/route
gh search code --owner {org} "<symbol-or-route>" --limit 50

# Confirm a candidate actually calls the changed surface
gh api -X GET search/code -f q='"<exact-string>" repo:{owner}/{consumer}'
```

Use the `repos` skill to know which repos are worth checking. For HTTP endpoints, also search client helpers that wrap the route, not just the literal path.

**Always state the outcome explicitly** in the review — either "No consumers of `<symbol>` found across A, B, C" or "consumer check was inconclusive (no catalog covers this surface)". Never silently skip: a broken consumer found later is worse than an honest "couldn't verify".

## Step 3 — Security review

Always apply the `security-review` skill as part of every full PR review — start from its trust-boundary step, then its checklist, and fold the findings (with severities) into the review. Say what you traced: which untrusted values the diff handles and where they end, or that the diff handles none. A bare "No security issues found" tells the reader nothing and is not an acceptable outcome.

## Step 4 — Post on GitHub (full reviews only)

The verdict is deterministic, driven by the severities from Step 2:

| Findings | Action |
|----------|--------|
| Any P0 or P1 | **Request changes** — block merge until resolved |
| Only P2, or none | **Approve** — safe to merge |

Start the review body with the head commit you read (`Reviewed at <short sha>`).

Never leave a comment-only review when a clear approval decision can be made. `--comment` is only for summary-adjacent feedback the user explicitly asked to post without a verdict, or when you're not the right approver.

```bash
# Approve — only P2 findings, or none
gh pr review {number} -R {owner}/{repo} --approve --body "<summary>"

# Request changes — at least one P0 or P1
gh pr review {number} -R {owner}/{repo} --request-changes --body "<summary>"

# Comment — only when a verdict isn't appropriate (see above)
gh pr review {number} -R {owner}/{repo} --comment --body "<summary>"
```

For line-level comments, batch them into one review via the API (one batched review > many drive-by comments):

```bash
gh api repos/{owner}/{repo}/pulls/{number}/reviews --method POST --input - <<'EOF'
{
  "event": "COMMENT",
  "body": "Overall summary here.",
  "comments": [
    {
      "path": "src/example.ts",
      "line": 42,
      "body": "[P1] `user` can be null here when the cache misses — guard with `if (!user) return null` to avoid the TypeError on line 43."
    }
  ]
}
EOF
```

When you know the exact fix, prefer a GitHub ```suggestion``` block in the comment body so the author can apply it with one click — a concrete replacement beats prose describing one.

**Tone for inline comments** — these comments are posted as a real GitHub user. Keep them constructive and specific:
- Lead with what's wrong, follow with the fix. ("X breaks when Y. Add Z.")
- No "nit:" pile-ons. If it's truly a nit, leave it out.
- No condescension. Assume the author had reasons; if you don't see them, ask instead of declaring.
- "Consider…" / "Could we…" for genuine suggestions; flat statements for bugs and security issues.

**Don't double-post**: if you already submitted a review on this PR at the current head, don't submit another one with overlapping comments unless the user explicitly asks for a re-review.

**New commits are new code.** If the head moved since your last review, your earlier verdict does not cover what was pushed. On a re-review, read `gh api repos/{owner}/{repo}/compare/{reviewed_sha}...{head_sha}` as code first, then report the status of the earlier findings.

## Step 5 — Report back to Slack

Use Slack mrkdwn (`*bold*`, `_italic_`, `<url|label>`, ` ``` ` for code blocks).

Structure:

1. **Verdict** — approved / changes requested / comments only / no GitHub action (for summary mode).
2. **Key findings** — top 3–5 issues, severity-ranked. Skip noise.
3. **Notes** — if you followed `REVIEW.md`, mention it. If the diff was too large for a full read, say so.
4. **Link** — PR URL.

No CI or approval status in a full-review report — only when the user asked for a status check.

Keep it scannable. The user is in Slack, not GitHub — they want the headline, not a transcript.

## Summary-only mode

When the user asked to summarize, not review:

1. **What changed** — describe the purpose and the actual mechanism, not just a file list. ("Adds Redis-backed rate limiting to the public API; new middleware in `src/limit.ts`, config in `config.yaml`.")
2. **CI status** — passing / failing / pending.
3. **Review status** — approved / changes requested / awaiting review.
4. **Blockers** — failing CI, requested changes, `do not merge` label, merge conflicts.
5. **Ready to merge?** — yes / no / not yet, with one-sentence reasoning.

Don't post anything on GitHub in this mode. Don't volunteer a code review the user didn't ask for.

## Edge cases

- **Forks** — `headRepository` in `gh pr view` may differ from the base. The diff comes from the base PR endpoint regardless, but if you need to clone, clone the head's repo at `headRefName`.
- **Closed/merged PRs** — read-only. Don't post reviews on a merged PR; if the user asks, point out it's already merged and offer a post-mortem summary instead.
- **Draft PRs** — usually skip the formal verdict (don't request-changes on a draft); a `--comment` review is fine if the author asked for early feedback.
- **`gh` 403 / no write access** — you can read but can't post. Tell the user; don't silently produce a review they can't publish.

## Quick reference: other useful gh commands

```bash
# Recent PRs in a repo
gh pr list -R {owner}/{repo} --limit 10 --json number,title,author,state,url

# PRs assigned to / authored by a user
gh pr list -R {owner}/{repo} --author {user} --json number,title,state,url

# Search across many repos
gh search prs --owner {org} --state open --json number,title,repository,url
```
