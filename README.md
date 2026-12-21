# Conventional Status

**A convention for AI agents to explain what their work makes possible, what remains uncertain, and where to follow progress.**

[Quick summary](#quick-summary) · [Intended use](#intended-use) · [Examples](#examples) · [Specification](#specification) · [Why use it?](#why-use-it) · [FAQ](#faq)

## Quick summary

```text
feat(uploads): People can resume interrupted uploads on the web, even after a refresh. (#42, !87)
```

Conventional Status gives each update a predictable shape. It borrows the type and scope from [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). A commit records a change to a codebase. A status tells someone following the work **what difference that change makes right now**.

```text
<type>[(<scope>)]: <value statement> (<references>)
```

The square brackets mark the optional part. In the example above, the four parts answer four questions.

- **Type** — What kind of work is this? `feat` introduces a capability.
- **Scope** — Where does it matter? `uploads` narrows the update to one part of the product.
- **Value statement** — What can someone do now? A refresh no longer costs them the progress they made.
- **References** — Where can I follow up? Issue `#42` tracks the outcome and merge request `!87` contains the change.

Try reading the sentence without its references. Would a teammate understand why the work matters without opening a ticket?

## Intended use

Use Conventional Status when an AI agent reports on tracked work in a chat, issue, pull request, merge request, or project update. People can use the same format. The reader should be able to decide whether to wait, try something, review a change, or help resolve a blocker.

An agent may read dozens of files, try several approaches, and make a series of commits before it learns something worth reporting. A single discovery can also warrant an update before the first line of code changes.

For example, a support engineer following a report of missing invoices needs to know which customers are affected. Finding that every missing invoice was paid in a different currency gives them a way to identify those customers. That is useful progress even while the cause remains unknown.

```text
bug(invoices): The export omits invoices paid in a second currency. Single-currency exports passed the same check. (#318)
```

### When to send an update

- **At the start**, state the intended benefit if it helps establish what success means.
- **During the work**, report a finding, a newly verified capability, or a change in scope that affects expectations.
- **When blocked**, explain what remains unavailable and what decision, access, or dependency would let the work continue.
- **At handover**, say what the next person can test or review and where.
- **At completion**, state the strongest outcome the evidence supports. Include any remaining limitation that matters to the reader.

If the team asks for a regular check-in, respect that schedule. When nothing has changed, say what is still pending. Keep command output, detailed reasoning about implementation choices, and test logs in the linked work.

## Examples

### One feature from investigation to release

The type and scope stay the same throughout. Each sentence captures a different fact about the same outcome.

**Starting work**

```text
feat(uploads): The goal is to let people continue a large upload without resending completed chunks. (#42)
```

**Partial success**

```text
feat(uploads): In local tests, uploads resume after a network drop. Refreshing the page still loses progress. (#42)
```

**Blocked by another change**

```text
feat(uploads): After a refresh, the browser cannot find the previous upload until the API returns a stable upload ID. (#42, #56)
```

**Ready for review**

```text
feat(uploads): Reviewers can now refresh the staging page mid-upload and see it continue from the last completed chunk. (#42, !87)
```

**Merged, awaiting release**

```text
feat(uploads): Resume support has merged for web uploads. People on the current release still need to restart. (#42, !87)
```

**Released**

```text
feat(uploads): People can now resume interrupted uploads on the web, even after a refresh. (#42, !87)
```

### A bug fix with a pull request

```text
bug(billing): Retrying a payment after a timeout now produces a single invoice in staging. (#91, PR #96)
```

### A measured improvement

```text
perf(search): Median search time fell from 1.2 s to 300 ms on the same 10,000-query staging benchmark. (#18, !24)
```

### A change that benefits developers

```text
docs(cli): Two first-time contributors ran the sample app using only the revised quickstart. (DEV-12, PR #31)
```

### A project-wide update without a scope

```text
ci: Contributors can now see which supported platforms failed directly in the pull request. (#64)
```

### A decision that needs an owner

```text
feat(exports): Finance needs to choose the reporting time zone before we can assign midnight payments to the correct day. (FIN-28, !93)
```

### A breaking change

```text
feat(api): Clients testing v2 must send a currency code with each amount. Requests without one now fail validation. (#71, PR #83)
```

### A rollback

```text
bug(uploads): We rolled back resume support after duplicate files appeared. Web users must restart interrupted uploads again. (#42, !92)
```

## Specification

The terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** follow [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119). They distinguish requirements, recommendations, and options.

### Structure

1. A status **MUST** occupy one logical line and describe one outcome. Visual wrapping is allowed. A report **MAY** contain several statuses, each on its own line.
2. A status **MUST** begin with a type. An optional scope **MAY** follow immediately. The prefix **MUST** end with a colon followed by one space.
3. The value statement **MUST** follow the prefix. One space and a parenthesised list of references **MUST** end the line. No punctuation follows the closing parenthesis.

### Type and scope

4. A type **MUST** begin with a lowercase ASCII letter and contain only lowercase ASCII letters, digits, and hyphens. It describes the nature of the work. A stage such as `blocked` or `done` **MUST NOT** replace the type.
5. Agents **SHOULD** use `feat` for a new capability and `bug` for incorrect behaviour under investigation or repair. Projects that use `fix` for bug fixes **MAY** retain that convention.
6. Projects **MAY** define additional types. Common choices include `perf` for performance, `docs` for documentation, `test` for verification, `ci` for automation, and `refactor` for internal design improvements.
7. A scope, when present, **MUST** be a non-empty name enclosed in parentheses immediately after the type. It **MUST NOT** contain parentheses or line breaks. It **SHOULD** use a familiar product, service, or component name.
8. Updates about the same outcome **SHOULD** retain the same type and scope while the work progresses. If investigation changes the understanding of the problem, the agent **MAY** correct the classification.

### Value statement

9. The statement **MUST** explain an intended benefit, an observed effect, a finding that changes what is known, or an obstacle to a specific outcome. A task title, ticket identifier, or activity report alone is insufficient.
10. The statement **SHOULD** identify the affected people or systems and use language the intended audience understands. It **MAY** contain more than one sentence when a qualification matters.
11. The agent **MUST** distinguish goals from observations. It **MUST NOT** imply that a change is available beyond the environment, release, or audience for which it has evidence.
12. A measured claim **MUST** identify what was measured. A comparison **SHOULD** include a baseline, units, and enough context to interpret the result.
13. A blocked update **MUST** identify the affected outcome and state what is needed to proceed, if known. If the cause is uncertain, the agent **MUST NOT** present a hypothesis as a confirmed cause.
14. A change that requires action from existing users **MUST** explain who is affected and what they need to do. A rollback or correction **MUST** make the current behaviour clear.

### References

15. Each status **MUST** end with at least one real reference to tracked work. References **MAY** be issue keys, pull or merge request identifiers, discussion links, or other stable URLs.
16. Multiple references **MUST** be separated by a comma and a space. The primary work item **SHOULD** come first, followed by related work and evidence. An agent **MUST NOT** invent identifiers.
17. References **MUST** be unambiguous in the destination. Use project-qualified identifiers or full URLs when a short number could point to another repository. Preserve the case of identifiers.
18. For plain-text parsing, the final parenthesised group **MUST** be reserved for references. Individual references **MUST NOT** contain literal parentheses or the separator sequence. Percent-encode these characters in URLs when necessary.

### Reporting changes

19. An agent **SHOULD** issue a new status when the outcome, supporting evidence, remaining risk, or action required changes materially. It **SHOULD NOT** repeat an unchanged update unless a check-in was requested.
20. If later evidence invalidates an earlier claim, the agent **MUST** correct it in the same reporting channel and reference the affected work. The correction **SHOULD** explain what readers can rely on now.

## Why use it?

Consider two updates about the same piece of work.

```text
Opened MR !87 for the upload retry story. All tests green.
```

```text
feat(uploads): In staging, a network drop no longer restarts a large upload. A page refresh still does. (#42, !87)
```

The first helps someone looking for the merge request. The second also tells a reviewer exactly what to try, gives support a limitation to communicate, and lets the person tracking delivery see what remains.

Consistent prefixes let tools group work by area. Trailing references connect a short update to its history. The sentence in between carries the information a person needs to make a decision.

## FAQ

### How does this relate to Conventional Commits?

The two conventions can coexist. A commit might record the addition of a retry handler. A status can explain whether customers still lose progress. Several commits may produce one meaningful status, and a single commit may lead to separate updates as it reaches staging and production.

### Does a status change a version number or close an issue?

No. A status has no automatic release or workflow meaning. A tool can index the type, scope, and references, but it should consult the source system for the authoritative issue, merge, or deployment state.

### Why keep the state in the sentence?

A single label such as “done” cannot tell you that a fix is live for web users while mobile users are waiting for an update. The sentence can express both facts.

### What if there is no customer-facing change?

Name the person or system that benefits. A maintainer who can reproduce a failure, an operator who can restore a backup, or a build that catches an incompatible API change all count. If the benefit is still a prediction, say so.

### What if there is no issue yet?

Use a relevant pull request, merge request, or stable discussion link. If nothing tracks the work, give a plain-language update until a reference exists. Never create a fictional ticket to satisfy the format.

### What if one task delivers several outcomes?

Give independently useful outcomes separate lines. They can share a reference. Keep related qualifications together so the reader sees the limitation alongside the claim.

### How should an agent adopt this convention?

Add the following instruction to the project's agent guidance.

> When reporting tracked work, use Conventional Status. Write one line per outcome. Start with the type and optional scope, explain what has changed for whom and where it has been verified, then end with the relevant references. State any remaining limitation or decision. Report progress when the reader learns something useful.

### How can I suggest a change?

[Open an issue on GitHub](https://github.com/flying-dice/conventional-status/issues/new) with an example of an update the convention struggles to express and the wording you would prefer.
