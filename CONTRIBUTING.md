# Contributing to Stacklok RFCs <!-- omit from toc -->

First off, thank you for taking the time to contribute to Stacklok projects! :+1: :tada:
This repository is released under the Apache 2.0 license. If you would like to
contribute an RFC or want to participate in the design process, this document
should help you get started.

## Table of contents <!-- omit from toc -->

- [Code of conduct](#code-of-conduct)
- [Reporting security vulnerabilities](#reporting-security-vulnerabilities)
- [Developer Certificate of Origin (DCO)](#developer-certificate-of-origin-dco)
- [How to contribute](#how-to-contribute)
  - [Using Discord Threads](#using-github-issues-and-discussions)
  - [Not sure how to start contributing?](#not-sure-how-to-start-contributing)
  - [RFC submission process](#rfc-submission-process)
  - [RFC file naming format](#rfc-file-naming-format)
  - [RFC content guidelines](#rfc-content-guidelines)
  - [Commit message guidelines](#commit-message-guidelines)

## Code of conduct

This project adheres to the
[Contributor Covenant](https://github.com/stacklok/toolhive/blob/main/CODE_OF_CONDUCT.md)
code of conduct. By participating, you are expected to uphold this code. Please
report unacceptable behavior to
[code-of-conduct@stacklok.dev](mailto:code-of-conduct@stacklok.dev).

## Reporting security vulnerabilities

If you think you have found a security vulnerability in any Stacklok project,
please DO NOT disclose it publicly until we've had a chance to fix it. Please
don't report security vulnerabilities using GitHub issues; instead, please
follow this
[process](https://github.com/stacklok/toolhive/blob/main/SECURITY.MD).

## Developer Certificate of Origin (DCO)

All commits must include a `Signed-off-by` trailer certifying that you agree to
the [Developer Certificate of Origin (DCO) 1.1](https://developercertificate.org/)
and have the right to submit the code under this project's open source license.

### Signing off commits

Add the `-s` (or `--signoff`) flag when committing:

```sh
git commit -s -m "feat: add example"
```

Git appends a trailer using your configured `user.name` and `user.email`:

```text
Signed-off-by: Jane Doe <jane@example.org>
```

GitHub private `users.noreply.github.com` addresses are accepted as long as the
name and email in `Signed-off-by` match the commit author or committer. Commits
made through the GitHub web UI are signed off automatically.

### Fixing commits that failed the DCO check

If you forgot `-s` on your most recent commit:

```sh
git commit --amend --no-edit --signoff
git push --force-with-lease
```

If multiple commits on your branch are missing a sign-off (replace `N` with the
number of commits on your branch):

```sh
git rebase --signoff HEAD~N
git push --force-with-lease
```

## How to contribute

### Using Discord Threads

You can reach out to the team using [Discord](https://discord.gg/stacklok),
which we use for all our interactions with users and contributors, and also
for RFC ideas and general design conversations. To avoid confusion, we
recommend using Discord threads, this will make easier to follow conversations.

If you have an idea for a significant change but aren't sure if it warrants an
RFC, start a thread first.

GitHub Issues in this repository are used to track RFC status and any
meta-discussions about the RFC process itself.

For general usage questions about our projects, please ask in
[our discussion forum](https://discord.gg/stacklok).

### Not sure how to start contributing?

If you're new to the RFC process:

1. Read through existing RFCs to understand the format and level of detail expected
2. Start with a thread on [Discord](https://discord.gg/stacklok) to validate your idea
3. Review the [RFC template](template.md) to understand what sections are required

### RFC submission process

1. **Start a thread (optional but recommended)**: Open a thread on Discord
   to gather initial feedback on your idea before investing time in a full RFC.

2. **Fork and create your RFC**:
   - Fork this repository to your own GitHub account
   - Copy `template.md` to `<project>/<PREFIX>-XXXX-descriptive-name.md`
     (e.g. `toolhive/THV-XXXX-descriptive-name.md`)
   - Keep `XXXX` as a placeholder while drafting, then rename the file to your PR number once the PR is open
   - Fill in all required sections of the template

3. **Submit a Pull Request**:
   - All commits must include a `Signed-off-by` trailer at the end of each commit
     message to indicate that the contributor agrees to the
     [Developer Certificate of Origin (DCO)](#developer-certificate-of-origin-dco)
   - Ensure the PR title clearly describes the RFC (e.g., "RFC: Add token exchange middleware")
   - Link to any related GitHub Discussions or issues in other repositories

4. **Address feedback**:
   - Respond to reviewer comments
   - Update the RFC based on feedback
   - Be prepared for multiple rounds of review

5. **RFC decision**:
   - Maintainers will make a decision to accept, reject, or postpone the RFC
   - The RFC status will be updated accordingly
   - Accepted RFCs can proceed to implementation

### RFC file naming format

All RFC files must follow this naming pattern:

```
{project}/{PREFIX}-{NUMBER}-{descriptive-name}.md
```

Where:
- `{project}` is the project folder (e.g. `toolhive`)
- `{PREFIX}` is that project's prefix (e.g. `THV`), listed in the [README](README.md#projects)
- `{NUMBER}` is a four-digit sequential number that must be equal to the PR number (e.g., 0001, 0002)
- `{descriptive-name}` is a short description in kebab-case

#### Examples of valid RFC names:
- `toolhive/THV-0001-token-exchange-middleware.md`
- `toolhive/THV-0002-kubernetes-crd-improvements.md`
- `toolhive/THV-0003-registry-api-v2.md`

A CI job will make sure you're following the right numbering.

### RFC content guidelines

A good RFC should:

- **Clearly state the problem**: Explain what problem you're trying to solve and
  why it matters
- **Be specific**: Include concrete examples, API definitions, and implementation
  details
- **Address security**: The Security Considerations section is required for all
  RFCs. Consider threats, authentication, authorization, data security, and
  mitigations
- **Consider alternatives**: Show that you've thought about other approaches and
  explain why your proposal is the best choice
- **Plan for compatibility**: Address backward and forward compatibility concerns
- **Include diagrams**: Use Mermaid diagrams to illustrate complex flows or
  architectures
- **Keep it focused**: Each RFC should address a single cohesive change. Split
  large proposals into multiple RFCs if needed

### Commit message guidelines

We follow the commit formatting recommendations found on
[Chris Beams' How to Write a Git Commit Message article](https://chris.beams.io/posts/git-commit/):

1. Separate subject from body with a blank line
1. Limit the subject line to 50 characters
1. Capitalize the subject line
1. Do not end the subject line with a period
1. Use the imperative mood in the subject line
1. Use the body to explain what and why vs. how
