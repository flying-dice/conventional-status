# Conventional Status

**AI agents use Conventional Commits syntax to explain what their work makes possible, what remains uncertain, and where to follow progress.**

[Quick summary](#quick-summary) · [Intended use](#intended-use) · [ShortForm](#shortform) · [Examples](#examples) · [Specification](#specification) · [Footer syntax](#supported-footer-syntax) · [Why use it?](#why-use-it) · [FAQ](#faq)

## Quick summary

Conventional Status uses [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) **exactly as written** to report progress. A commit explains a change to the codebase. A status explains what that work means for the people following it.

```text
feat(uploads): Web users can resume interrupted uploads on staging

Refreshing the page used to discard every completed chunk. In staging,
the browser now resumes from the last chunk the server acknowledged.

Mobile uploads still restart after a refresh. The web change is ready
for review.

Refs: #42
Refs: !87
```

The same update can be as short as its subject.

```text
feat(uploads): Web users can resume interrupted uploads on staging
```

Use the **description** to express the value and its current state. Use the **body** for evidence, limitations, or a decision that needs attention. Use **footers** to connect the update to issues, pull requests, merge requests, or other context.

A useful test is to read the subject on its own. Would a teammate understand why the work matters without opening a ticket?

## Intended use

Use Conventional Status when an AI agent reports on tracked work in a chat, issue, pull request, merge request, or project update. People can use the same format. The reader should be able to decide whether to wait, try something, review a change, or help resolve a blocker.

An agent may read dozens of files, try several approaches, and make a series of commits before it learns something worth reporting. A single discovery can also warrant an update before the first line of code changes.

For example, a support engineer following a report of missing invoices needs to know which customers are affected. Finding that every missing invoice was paid in a different currency gives them a way to identify those customers. That is useful progress even while the cause remains unknown.

```text
fix(invoices): The export omits invoices paid in a second currency. Single-currency exports passed the same check.

Refs: #318
```

### When to send an update

- **At the start**, state the intended benefit if it helps establish what success means.
- **During the work**, report a finding, a newly verified capability, or a change in scope that affects expectations.
- **When blocked**, explain what remains unavailable and what decision, access, or dependency would let the work continue.
- **At handover**, say what the next person can test or review and where.
- **At completion**, state the strongest outcome the evidence supports. Include any remaining limitation that matters to the reader.

If the team asks for a regular check-in, respect that schedule. When nothing has changed, say what is still pending. Keep command output, detailed reasoning about implementation choices, and test logs in the linked work.

## ShortForm

Use ShortForm for a chat update, stand-up, or activity feed. Each update is a single Conventional Commits subject. Start the description with an emoji, say what changed for whom, and finish with a short reference when useful.

```text
feat(uploads): 🚧 Uploads resume after a network drop in local tests (#42)
feat(uploads): 🛑 Refresh still loses progress until the API returns an upload ID (#56)
feat(uploads): 👀 Reviewers can try resuming uploads on staging (!87)
feat(uploads): ✅ Web users can now resume uploads after a refresh (#42)
```

Here, 🚧 means work in progress, 🛑 blocked, 👀 ready for review, and ✅ released. These are suggested cues. Keep the words clear enough to stand alone without the emoji.

The emoji and inline reference are part of the description. Use the full form when you need a body or separate footers such as `Status:` and `Refs:`.

## Examples

### One feature from investigation to release

The type and scope stay the same throughout. Each message captures a different fact about the same outcome.

**Starting work**

```text
feat(uploads): The goal is to let people continue a large upload without resending completed chunks.

Refs: #42
```

**Partial success**

```text
feat(uploads): Uploads resume after a network drop in local tests

Refreshing the page still loses progress.

Refs: #42
```

**Blocked by another change**

```text
feat(uploads): After a refresh, the browser cannot find the previous upload until the API returns a stable upload ID.

Refs: #42
Refs: #56
```

**Ready for review**

```text
feat(uploads): Reviewers can now refresh the staging page mid-upload and see it continue from the last completed chunk.

Refs: #42
Refs: !87
```

**Merged, awaiting release**

```text
feat(uploads): Resume support has merged for web uploads

People on the current release still need to restart.

Refs: #42
Refs: !87
```

**Released**

```text
feat(uploads): People can now resume interrupted uploads on the web, even after a refresh.

Refs: #42
Refs: !87
```

### A bug fix with a pull request

```text
fix(billing): Retrying a payment after a timeout now produces a single invoice in staging.

Refs: #91
Refs: PR #96
```

### A measured improvement

```text
perf(search): Median search time fell from 1.2 s to 300 ms on the same 10,000-query staging benchmark.

Refs: #18
Refs: !24
```

### A change that benefits developers

```text
docs(cli): Two first-time contributors ran the sample app using only the revised quickstart.

Refs: DEV-12
Refs: PR #31
```

### A project-wide update without a scope

```text
ci: Contributors can now see which supported platforms failed directly in the pull request.

Refs: #64
```

### A decision that needs an owner

```text
feat(exports): Finance needs to choose the reporting time zone before we can assign midnight payments to the correct day.

Refs: FIN-28
Refs: !93
```

### A breaking change marked in the subject

```text
feat(api)!: Clients testing v2 must now supply a currency code with each amount
```

### A breaking change with a multiline footer

```text
feat(api): Clients can specify the currency of each payment in v2

BREAKING CHANGE: Requests without a currency code now fail validation.
Clients that relied on the account default must send that currency explicitly.
Refs: #71
Refs: PR #83
```

### Both breaking change markers and a hash reference

```text
feat(api)!: The v2 payment endpoint now requires a currency code

The sandbox accepts the new format. Production still runs v1.

BREAKING CHANGE: Include a currency code with every amount sent to v2.
Refs #71
```

### A rollback

```text
fix(uploads): Web users must restart interrupted uploads again

We rolled back resume support after duplicate files appeared.

Refs: #42
Refs: !92
```

## Specification

The [Conventional Commits 1.0.0 specification](https://www.conventionalcommits.org/en/v1.0.0/#specification) is the normative definition of the message format. Conventional Status adds **no syntax, required fields, reserved types, or parsing rules**. Use the same parser and the same configuration for both.

The following guide summarises that specification. The guidance on reporting progress describes how to use the format.

```text
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

The brackets indicate optional elements. The exclamation mark, when present, is literal.

### Type, scope, and description

Start with a type, optionally followed by a scope in parentheses. Put the breaking change marker, if needed, immediately before the colon. A space separates the colon from the description.

Use `feat` for a new feature and `fix` for a bug fix. Other types are allowed, including `docs`, `perf`, `test`, `refactor`, and `ci`. A scope names the part of the codebase involved, as in `fix(billing)`.

For a status, put the outcome in the description. If the fix has only been verified in staging, say so in the subject so that readers who see a preview understand its reach.

### Body

Leave a blank line after the description before starting the body. The body is free-form and can span several paragraphs. It can stand alone without footers.

```text
fix(billing): Retrying a timed-out payment creates only one invoice in staging

We reproduced the original failure by dropping the connection after
the payment succeeded but before the browser received a response.

The same test now produces one invoice across three retries.
We have yet to verify retries from the mobile app.
```

### Footers

Leave a blank line before the footer block, whether it follows the body or the subject directly. Each footer starts with a token. The separator is either a colon and space or a space and hash sign. Both forms below are valid.

```text
Refs: #42
Refs #42
```

Use hyphens within a multiword token, as in `Reviewed-by`. The special token `BREAKING CHANGE` allows a space. A value can span several lines and include spaces. It continues until the next valid token and separator begin another footer or the message ends.

```text
fix(search): Results now match accented names in staging

Refs: SEARCH-12
Tested-by: Alex Rivera
Refs: !84
```

`Refs` is a useful convention for linking tracked work. It is optional, can appear more than once, and has no prescribed position among footers. Use identifiers that readers can resolve in the current project, or full URLs when the work spans repositories.

### Supported footer syntax

A footer can describe a relationship or trigger an action. Conventional Commits defines how to write it. The platform reading the message decides what happens next.

#### Issue references and closing keywords

The table shows **automatic issue closure** under the default settings. The closing verbs have the same effect wherever supported. Choose the one that best describes the outcome.

| Footer | Intended meaning | GitHub | GitLab |
| --- | --- | --- | --- |
| `Refs: #42` | Reference ongoing work | No | No |
| `Closes #42` | Complete an issue | Yes | Yes |
| `Fixes #42` | Correct a defect | Yes | Yes |
| `Resolves #42` | Resolve a problem | Yes | Yes |
| `Implements #42` | Deliver a requirement | No | Yes |

Both platforms recognise `close`, `closes`, `closed`, `fix`, `fixes`, `fixed`, `resolve`, `resolves`, and `resolved`. GitLab also recognises `closing`, `fixing`, `resolving`, `implement`, `implements`, `implemented`, and `implementing`.

Use `Refs` for progress reports. A closing keyword in a chat message or ordinary issue comment does not close an issue. In a commit message or a pull or merge request description, it can close the issue when the change reaches the default branch. Check the intended effect before copying a status into one of those places.

```text
feat(uploads): Web users can resume uploads after a refresh

The browser resumes from the last completed chunk. Mobile users
still need to restart interrupted uploads.

Closes #42
Refs: #43
Refs: !87
```

Here, the web change completes issue #42. Mobile work remains open in #43, and !87 identifies the GitLab merge request. To close several issues across both platforms, repeat the keyword for each issue on its own line. For another repository, use a qualified reference such as `Refs: owner/repository#42`. The colon form also works for references that do not start with a hash, such as `Refs: !87`.

See [GitHub’s closing keywords](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue) and [GitLab’s closing patterns](https://docs.gitlab.com/user/project/issues/managing_issues/#closing-issues-automatically). GitLab Self-Managed administrators can customise the pattern, and projects can disable automatic closure.

#### Relationships, attribution, and compatibility

These examples use the same footer syntax. Relationship and attribution tokens are optional conventions. Do not assume they create tracker relationships, grant approval, or verify a test run.

| Footer | What it communicates |
| --- | --- |
| `Status: …` | Reports the current state of the work, for example `Status: In review`. The project chooses the wording. |
| `Blocked-by: #56` | Work cannot proceed until the blocker is removed. |
| `Depends-on: #56` | The outcome requires another change. |
| `Related-to: #56` | The work shares context with another issue. |
| `Supersedes: #56` | This work replaces an earlier approach. |
| `Reviewed-by: Alex Rivera` | Alex reviewed the change. |
| `Tested-by: Sam Chen` | Sam tested the change. |
| `BREAKING CHANGE: Send a currency code with every amount.` | Existing clients must change how they submit amounts. |

Only credit people for reviews or tests they actually performed. The breaking change footer has a defined meaning in Conventional Commits and may affect release automation.

### Breaking changes

Indicate an incompatible change with `!` in the prefix, a `BREAKING CHANGE: ` footer describing the impact, or both. When the prefix is the only marker, the description explains the incompatibility. Any type can carry a breaking change.

Conventional Commits treats the elements of the format case-insensitively except for the uppercase breaking change token. `BREAKING-CHANGE` and `BREAKING CHANGE` have the same meaning as footer tokens.

### Reporting guidance

- **Distinguish intent from evidence.** Say what you aim to deliver, what you observed, and where it works. A successful staging test leaves production behaviour unverified.
- **Make measurements interpretable.** Include the baseline, units, and relevant conditions when reporting an improvement.
- **Make blockers actionable.** Explain the effect on the outcome and what would let work continue. Identify uncertainty when the cause is unknown.
- **Correct the record.** If new evidence changes an earlier conclusion, tell the same audience what they can rely on now.
- **Link to real work.** When references are available, include them as footers. Leave them out when there is nothing to link.

## Why use it?

Consider two updates about the same piece of work.

```text
Opened MR !87 for the upload retry story. All tests green.
```

```text
feat(uploads): In staging, a network drop no longer restarts a large upload. A page refresh still does.

Refs: #42
Refs: !87
```

The first helps someone looking for the merge request. The second also tells a reviewer exactly what to try, gives support a limitation to communicate, and lets the person tracking delivery see what remains.

Consistent prefixes let tools group work by area. References connect an update to its history. The description and body give readers the information they need to make a decision.

## FAQ

### How does this relate to Conventional Commits?

The two conventions can coexist. A commit might record the addition of a retry handler. A status can explain whether customers still lose progress. Several commits may produce one meaningful status, and a single commit may lead to separate updates as it reaches staging and production.

### Does a status change a version number or close an issue?

No. Reporting a status does not itself create a commit or trigger a release. If you reuse a status as a commit message, your usual release automation applies. A tool can index the type, scope, and references, but it should consult the source system for the authoritative issue, merge, or deployment state.

### Where does the current state belong?

A single label such as “done” cannot tell you that a fix is live for web users while mobile users are waiting for an update. Put the most important distinction in the description and expand on it in the body.

### What if there is no customer-facing change?

Name the person or system that benefits. A maintainer who can reproduce a failure, an operator who can restore a backup, or a build that catches an incompatible API change all count. If the benefit is still a prediction, say so.

### Can I use an existing Conventional Commits parser?

Yes. Pass it the entire message, including blank lines. Keep any project-specific lint rules separate from the format. A parser can identify a footer. It cannot verify that the referenced work shipped.

### What if there is no issue yet?

Omit the footer, or link a relevant discussion or merge request. A subject alone is a complete message.

### What if one task delivers several outcomes?

Keep related results together in the body. If the outcomes deserve independent updates, send separate messages. They can reference the same issue.

### How should an agent adopt this convention?

Add the following instruction to the project's agent guidance.

> Use Conventional Commits 1.0.0 syntax for status updates. Describe the value of the work and its current state in the subject. Use the body when evidence, limitations, or next steps need explanation. Include relevant tracked work in Refs footers when available. Send an update when the reader learns something useful.

### How can I suggest a change?

[Open an issue on GitHub](https://github.com/flying-dice/conventional-status/issues/new) with an example of an update the convention struggles to express and the wording you would prefer.
