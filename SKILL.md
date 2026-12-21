---
name: conventional-status
description: Write value-oriented progress updates using Conventional Commits syntax. Use for tracked work, stand-ups, blocker reports, review handovers, and release updates in chat, issues, pull requests, or merge requests. Supports full messages and one-line ShortForm updates.
---

# Conventional Status

Tell the reader what changed for whom, where it works, and what still needs attention. Use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) syntax unchanged.

## Decide what to report

1. Check the latest available evidence for the work, such as test results, review state, deployment records, or observations supplied by the user. Distinguish planned, tested, merged, and released work.
2. Identify what the reader has learned since the previous update. Report a useful finding, a capability, a limitation, or a decision needed. If a requested check-in has no new evidence, state what remains pending.
3. Choose the type for the underlying change. Use `feat` for a feature, `fix` for a defect correction, or another appropriate project type such as `perf`, `docs`, or `ci`. Keep the type and optional scope stable as the work progresses.
4. Write a subject that makes sense without opening a ticket. Include the environment when it limits the claim. Separate independent outcomes into distinct messages.

## Full form

Use this for detailed reports, handovers, and updates that need structured references. A subject alone is valid. Separate the optional body and footer block from the preceding section with a blank line.

```text
feat(uploads): Web users can resume interrupted uploads on staging

Refreshing the page now preserves completed chunks. The same test
on mobile still restarts the upload.

Reviewers can reproduce the web result by refreshing mid-upload.

Status: In review
Refs: #42
Refs: !87
```

- Use as many paragraphs as needed. For blockers, explain the impact and what would unblock the work. For measured improvements, include the baseline, result, units, and test conditions.
- Use optional `Status:` with the project's own wording. Use `Refs: #42` or `Refs #42` for tracked work. Repeat footers for multiple references. Use qualified references or URLs across projects. Omit unavailable references.
- Use `Blocked-by:`, `Depends-on:`, or `Related-to:` when the relationship helps the reader. Attribute reviews or tests only when confirmed.
- Prefer neutral references for progress. In commits and PR or MR descriptions, use `Closes`, `Fixes`, or `Resolves` only when automatic closure is intended. GitLab also supports `Implements` by default.
- For an incompatible change, place `!` immediately before the subject colon and describe the impact in the subject, or add a `BREAKING CHANGE:` footer explaining the required migration. Both markers may appear together.

## ShortForm

Use for a requested one-liner, stand-up, chat update, or activity feed. Write one subject per outcome. Put the emoji after the colon and space. An optional inline reference belongs to the description. Keep the meaning clear without the emoji.

```text
feat(uploads): 🚧 Uploads resume after a network drop in local tests (#42)
feat(uploads): 🛑 Refresh still loses progress until the API returns an upload ID (#56)
feat(uploads): 👀 Reviewers can try resuming uploads on staging (!87)
feat(uploads): ✅ Web users can now resume uploads after a refresh (#42)
```

These cues suggest work in progress, blocked, ready for review, and released. Use only the line supported by current evidence. Use full form when separate footers are needed.

## Before returning the update

Check every claim, identifier, and attribution against the actual work. Replace all example details. Correct earlier claims if evidence changed. When asked for a status message, return the message directly without a preamble.

See the [Conventional Status guide](https://flying-dice.github.io/conventional-status/) for more examples and platform behaviour.
