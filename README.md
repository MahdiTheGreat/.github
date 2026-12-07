# Central Repository Configuration (`MahdiTheGreat/.github`)

This repository serves as the single source of truth for the master [`LICENSE`](LICENSE) across all repositories owned by `MahdiTheGreat`.

## How Automatic Sync Works

1. Editing [`LICENSE`](LICENSE) on `main` (or manually triggering the **Sync Master License to All Repositories** workflow under **Actions**) runs [`.github/workflows/sync-license.yml`](.github/workflows/sync-license.yml).
2. The workflow updates `LICENSE` in every owned non-archived repository whenever its contents differ from the master file.

### One-Time Setup for GitHub Actions Auto-Sync
GitHub's default `GITHUB_TOKEN` only has write access to this single repository. To allow the GitHub Action to push updates to your other repositories automatically whenever you edit `LICENSE` on GitHub:

1. Create a GitHub Personal Access Token (`repo` scope for classic tokens, or fine-grained token with **Contents: Read and write** across **All repositories**).
2. Open **Settings -> Secrets and variables -> Actions** in `MahdiTheGreat/.github`.
3. Add a repository secret named **`REPO_SYNC_TOKEN`** with that token.
