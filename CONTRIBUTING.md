# Contributing to Applied Engineering Lab

Thank you for contributing. These guidelines help us work consistently and make reviews easier.

## 1. Issues first

- Create or select an Issue before starting substantial work.
- Clarify the expected outcome and acceptance criteria.
- Link your Pull Request to the Issue (for example, `Closes #12`).

## 2. Branching

Do not work directly on `main`.

Use these branch prefixes:
- `feature/<issue-number>-short-description`
- `fix/<issue-number>-short-description`
- `docs/<issue-number>-short-description`
- `chore/<issue-number>-short-description`

Examples:
- `feature/12-add-task-filter`
- `fix/18-task-delete-error`
- `docs/21-update-setup-guide`

If a project uses Jira, include the Jira issue key as well, such as `feature/MTT-12-add-task-filter`.

## 3. Commit messages

Write concise, meaningful commit messages in the imperative mood.

Examples:
- `Add task completion toggle`
- `Fix empty task validation`
- `Document local setup`

Include the related Issue/Jira key when available, e.g. `MTT-12 Add task completion toggle`.

## 4. Pull Requests

- Use the Pull Request template.
- Keep PRs focused and reasonably small.
- Explain what changed and how you tested it.
- Link related issues.
- Do not merge your own PR without a review from another member, unless the team explicitly agrees that a solo change is an exception.
- Resolve review conversations before merging.

## 5. Quality checks

Before requesting review:
- Run the project's documented checks and tests.
- Check your own diff.
- Update documentation if behavior or setup changes.
- Remove debug code and unused files.
- Never commit credentials, secrets, personal data, or generated files that do not belong in the repository.

## 6. Review expectations

Reviewers should:
- Be respectful and constructive.
- Focus on correctness, maintainability, security, and clarity.
- Ask questions when context is missing.
- Approve only after they have reviewed the changes and relevant checks.

## 7. Merging

Merge only when:
- Required CI checks pass.
- At least one teammate has approved the changes (where review is required).
- Review conversations are resolved.
- The PR is connected to its Issue.

Use the repository's agreed merge strategy. For beginner projects, Squash and merge is a reasonable default to keep `main` history tidy.

## 8. Security

Never commit passwords, API keys, access tokens, private keys, or `.env` files containing secrets. If a secret is accidentally committed, revoke/rotate it immediately; removing it from Git history alone is not sufficient.
