# Issue-to-PR Hub

Turn a patch in a GitHub issue into a pull request you can review. This is for repository owners whose assistant, bot, or CI job can read the repo and open issues but cannot create branches, commit, or push. The workflow does the Git work inside GitHub Actions. You decide which patches become PRs and which PRs merge.

1. **Post:** The tool puts a `git format-patch` patch in an open issue in your repository.
2. **Label:** After checking the patch, the repository owner adds `apply-patch`.
3. **Review:** GitHub Actions applies the patch to the current default branch and opens a PR from a new branch. Review the diff and checks before merging.

## When to use it

Use it when your tool can propose a patch but cannot turn it into a branch, or when you want an owner to decide which patches become PRs. For example, with the current Instinct GitHub connection used to test this project, Instinct can open issues and open PRs from existing branches, but cannot create a branch, commit, or push. The issue carries the patch across that gap. The workflow is not specific to Instinct.

If your tool can already create branches, push commits, and open PRs, use that route unless you specifically want the owner-only label step.

## Get started

- **One repository:** [Install the workflow directly](SETUP.md#option-1-install-directly-no-token). Use the GitHub web editor, even on a phone. No personal access token needed.
- **Several repositories:** [Set up your own private installer](SETUP.md#option-2-set-up-a-private-installer). It opens an installation PR for each target. Use a short-lived token restricted to selected target repos. This public repository is a reference, not a hosted installer.
- **Already installed:** [Turn an issue into a PR](SETUP.md#turn-an-issue-into-a-pr).

## Limits

This build supports public and private repositories owned by a personal GitHub account. It does not support organization-owned repositories or repositories you do not own. Opening an issue does not trigger this workflow; each patch needs the owner's label. The workflow will not accept changes under `.github/workflows/`, approve or merge a PR, or bypass repository rules. Use the web editor for workflow-file changes.

## License

[MIT](LICENSE). You can copy, modify and redistribute the project under the license terms. Keep the copyright and permission notices in copies or substantial portions.
