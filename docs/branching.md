# Branching

- Production: what's live. Changes arrive by a release PR from Staging, or a hotfix.
- Staging: where changes are tested. Changes arrive by PRs from feature branches.
- feature/<ticket>-<description>: one change, from Staging, deleted after merging.
- hotfix/<ticket>-<description>: urgent fix, from Production, back-merged into Staging.
