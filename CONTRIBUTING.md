# Contributing

1. **Start from an issue.** Every change has a GitHub Issue. Use the issue forms and
   fill in the type, module and priority; add the audit and user-story references
   where they apply. Record decisions and progress as comments on the issue.
2. **Branch** as `<prefix>/<issue-id>-<short-slug>`, for example `fix/142-login-timeout`.
   The issue's type decides the prefix: `fix/` for a bug; `feat/` for a feature, enhancement
   or user story; `chore/` for a task or audit. Start the pull request title with the same word.
3. **Commit** with [Conventional Commits](https://www.conventionalcommits.org/) and the
   issue ID, for example `fix(auth): handle expired sessions (#142)`.
4. **Open a pull request** that says `Closes #142`, with test evidence. Never push
   directly to the default branch.
5. **GitHub Actions** run only on pull requests into `main`, `master` or `release/**`
   (checks only), on pushes to those branches, and on `vX.Y.Z` tags. Don't add other
   triggers without an approved issue.
6. **Changelog:** add an entry under *Unreleased* in `CHANGELOG.md`, with the issue ID.
   User-facing "What's New?" text is written separately, in plain language, with no
   issue IDs or labels.
