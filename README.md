# Conventional Status

**A one-line convention for AI agents to report what’s changing, who benefits, and where to follow the work.**

[Quick summary](#quick-summary) · [Examples](#examples) · [Specification](#specification) · [FAQ](#faq)

## Quick summary

```text
feat(uploads): People can now resume interrupted uploads on the web. (#42, !87)
```

Conventional Status borrows the type and scope from [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). The rest of the line answers one question for the reader — **what difference does this work make right now?**

```text
<type>[(<scope>)]: <value statement> (<references>)
```

Remove the references and read the sentence aloud. If all you learn is that an agent opened a merge request, ran tests, or finished a ticket, say what that work makes possible.

## Examples

### One outcome as the work progresses

**In progress**

```text
feat(uploads): Web uploads resume after a network drop in local tests. Refreshing still loses progress. (#42)
```

**Blocked**

```text
feat(uploads): Resuming after a refresh is blocked until the API returns an upload ID. (#42, #56)
```

**In review**

```text
feat(uploads): On staging, people can resume uploads after a refresh. The change is in review. (#42, !87)
```

**Released**

```text
feat(uploads): People can now resume interrupted uploads on the web, even after a refresh. (#42, !87)
```

### More kinds of value

```text
bug(billing): Retrying a payment no longer creates a second invoice. (#91, PR #96)
perf(search): Median search time fell from 1.2 s to 300 ms in the staging benchmark. (#18, !24)
docs(cli): New contributors can run their first app using the quickstart alone. (DEV-12, PR #31)
```

## Specification

1. Each update **MUST** describe one outcome on one line.
2. Start with a lowercase **type** describing the work, such as `feat`, `bug`, `perf`, or `docs`. Projects **MAY** define other types.
3. An optional **scope** in parentheses names the affected area. Follow the prefix with a colon and a space.
4. The **value statement** **MUST** describe a capability, a problem under investigation or resolved, or a measurable effect. Name the beneficiary when it helps the reader.
5. The agent **MUST** distinguish intended, verified, and released outcomes. Say where a result was observed. If blocked, name the impact and what would unblock it.
6. End with one or more **references** in parentheses, separated by commas. Put the tracked issue first when available, followed by related issues, pull requests, or merge requests. Use real identifiers or links.
7. Agents **SHOULD** post when the outcome, evidence, or blocker changes. Skip updates that only repeat the last status.

## FAQ

**What if the work has just started?**

State the intended benefit and make the uncertainty explicit.

```text
bug(checkout): Investigating how to keep shoppers’ baskets intact when they sign in. (#73)
```

**Should the type change to `blocked` or `done`?**

Keep the type stable. A feature is still a feature while blocked. The sentence tells readers where it stands.
