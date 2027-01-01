# Git and GitHub

## Git

- Use underscores in branch names, never slashes (eg: `add_new_feature`, not `feature/add-new-feature`). Some tooling breaks on `/` in branch names
- Prefer SSH remotes for GitHub (eg: `git@github.com:user/repo.git`)
- Sign every commit (eg: with an SSH signing key) so it shows as Verified on GitHub. Never turn signing off to get a commit through
- Always use Conventional Commits (eg: `fix:`, `feat:`, `chore:`) for commit messages and PR titles
- When a PR title references a ticket, keep the Conventional Commit type first and put the ticket key at the end (eg: `refactor!: upgrade to golangci-lint v2 (ABC-123)`, not `ABC-123: refactor!: ...`)
- Never merge the default branch into a PR branch to update it. Rebase the PR branch onto the default branch instead, then force-push with lease
- Keep structural moves (renames, reordering) in separate commits from content or logic changes so each is easy to review
- Start `.gitattributes` with `* text=auto` and mark cassettes and generated docs `-diff` and `linguist-generated` so they stay out of diffs and language stats
- Keep issues, PR descriptions and comments short. Say it with less when possible, and only add detail to explain edge cases, oddities or context that isn't readily available

## GitHub

These settings apply to my personal repos and the Shield Management and Golf Rocket orgs. There are exceptions, but the large majority follow the same conventions:

- Use `main` as the default branch
- Allow squash merges only, and automatically delete head branches after a merge
- Protect `main` on active repos so changes go through pull requests: set `required_pull_request_reviews` with 0 required approving reviews so solo merges work, `enforce_admins: true`, `allow_force_pushes: false` and `allow_deletions: false`. GitHub Free limits branch protection to public repos
  - Exceptions where direct pushes to `main` are intentional: automatically synced vaults, automated package/formula taps, directly synced dotfiles, and sandbox, practice or human-code repos
- Keep pull requests open to everyone, so outside contributions are welcome. Repos meant only for me or with personal authorship (eg: `brain`, `styles`, my profile README) limit pull requests to collaborators only
- Use the shared [composite-actions](https://github.com/Justintime50/composite-actions) `bootstrap-*` actions and `shell-lint` workflow at the `@v1` version tag for CI setup and shell linting
- Default the workflow token (`GITHUB_TOKEN`) to read-only, and don't let it approve pull requests. A workflow that needs write access declares it with a `permissions:` block
- Turn off Dependabot alerts and security updates
- Turn on secret scanning and push protection. Private repos on the free plan can't enable them
- Turn off wikis and projects. Issues are set per repo
- Give each repo YAML issue forms for bug reports and feature requests (`.github/ISSUE_TEMPLATE/bug_report.yml`, `feature_request.yml`) and a `.github/PULL_REQUEST_TEMPLATE.md` with Description, Testing and Pull Request Type sections

## CI

- Scope CI triggers to `push` on `main`, `pull_request`, and `workflow_dispatch` so PR branches don't trigger duplicate CI runs and CI can be run manually; leave release, tag, and scheduled workflows untouched
- Omit `paths:` and `paths-ignore:` filters on standard CI workflows so config and manifest changes aren't skipped and required checks don't hang
- Use bare keys with no trailing `~` for null YAML triggers under `on:` (eg: `pull_request:` and `workflow_dispatch:`), never mixing bare `key:` with `key: ~`
- When a project uses a justfile, install `just` in CI and run the same recipes developers run locally (eg: `just install`, `just lint`, `just test`, `just coverage`) instead of calling tools directly in workflow steps
- Split CI into a lint job that runs once on the newest language version and a test job that runs across a matrix of every supported version
- Upload coverage reports and deploy docs only from the default branch (eg: `if: github.ref == 'refs/heads/main'`); pull requests still run the coverage check

## Releases

- Cut releases with a `just release <tag> <target>` recipe that wraps `gh release create`. For registries that need a push, publishing the release triggers a workflow that builds the package, publishes it and attaches the built artifacts (eg: Packagist and the Go proxy read the tag instead)
- Publish from CI with the registry's trusted publishing (OIDC, `id-token: write`) instead of a long-lived token wherever the registry supports it
