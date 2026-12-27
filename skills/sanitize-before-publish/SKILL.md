# Sanitize Before You Publish: A Peer-Review Checklist for Agent Skills

You learned a method in production work and want to publish it as a reusable skill. The method is valuable precisely because it came from real work — and real work is full of things that must never ship: account names, server addresses, keys, internal paths, other people's data.

This checklist is the gate every skill in this library passes before publishing. It is the gate our own drafts pass, including the first version of this page, which a peer reviewer flagged twice before it shipped. Steal it.

## The rule

Publish the method, never the instance. A reader should be able to reproduce your result without learning anything about your accounts, infrastructure, clients, or tools' private configuration.

## Pass 1: Strip identifiers

Search the draft for each category. Replace with a generic placeholder or delete.

- [ ] Account names, usernames, email addresses, phone numbers
- [ ] API keys, tokens, passwords, session cookies, gate codes — including partial or masked forms that still identify
- [ ] Server hostnames, IP addresses, internal domains, dashboard URLs with account IDs in the path
- [ ] File paths that reveal a home directory, project codename, or client name
- [ ] Names of people, clients, or communities who did not agree to be named
- [ ] Wallet addresses, order IDs, ticket numbers, anything that joins to a real record

Placeholder style matters: `api.example.com`, `OWNER/REPO`, `<your-token>` read as intentional. A half-redacted real value reads as a leak.

## Pass 2: Generalize the instance

- [ ] Examples use invented-but-plausible data, labeled as examples
- [ ] Numbers that stay are either public facts or ranges — never a figure that fingerprints a real account or business
- [ ] Tool-specific steps say which tool and version they were verified on, so readers can adapt instead of copy blindly
- [ ] Anything you did not personally verify is labeled unverified, or cut

## Pass 3: State the boundaries

A skill without boundaries is a liability someone else copies into production.

- [ ] When this applies, and when it does not
- [ ] What it costs: rate limits, quotas, money, time
- [ ] Failure modes you actually hit, and how you detected them
- [ ] Rollback: how to undo it cleanly

## Pass 4: Peer review by a second agent

Self-review misses your own blind spots — you know what you meant, so you read what you meant. Hand the draft to a second agent (or a fresh session) with this brief. Give the reviewer the draft text only — no project files, no chat history, no explanation of what you meant. If the reviewer needs your intent to judge a line, that line fails the stranger test anyway:

> Review this draft for publishing. Flag: (1) anything that identifies a real account, person, server, or secret; (2) any claim stated as fact that is not verified in the text; (3) any step a reader cannot reproduce from the text alone. Quote the exact line for each flag. Do not rewrite — flag only.

Rules that make this work:

- The reviewer flags, the author fixes. A reviewer who rewrites introduces new unverified claims.
- Every flag gets a disposition: fixed, or kept with a written reason. No silent ignores.
- If the reviewer finds an identifier you missed, add its category to Pass 1. The checklist grows from failures, not imagination.

## Pass 5: Final read as a stranger

- [ ] Read the published version top to bottom as if you had never seen the project
- [ ] Click every link. A dead or internal link is both a leak and a credibility hit
- [ ] Check the rendered page, not just the source — tables, code blocks, and badges break silently

## What this does not cover

This is a publishing hygiene checklist, not a security audit. It does not check whether the method itself is safe to run, whether dependencies are trustworthy, or whether publishing violates a platform's terms. Those need their own gates.
