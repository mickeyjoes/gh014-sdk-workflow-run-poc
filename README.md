# GH-014 Hosted PoC Mirror

This repository is a controlled hosted reproduction for the `workflow_run.head_branch`
command injection issue identified in `vercel/sdk`.

It keeps the vulnerable `Auto-merge Speakeasy PRs` workflow logic and adds a minimal
`Test` workflow so the trust boundary can be exercised safely on GitHub-hosted Actions
without sending a PR to the upstream Vercel repository.
