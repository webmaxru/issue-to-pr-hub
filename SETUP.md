# Set up issue-to-PR from the GitHub website

Use GitHub in a desktop or mobile browser, signed in as the personal account that owns the target. On a phone, request the desktop site if a button or input is hidden. Start with an active repository with a default branch (add a README if it is empty) and enable Issues and Actions. You can copy the workflow files under the [MIT License](LICENSE).

## Option 1: Install directly (no token)

1. Open [the target workflow](target-workflow.yml) and use **Raw** or the file view's copy button to copy the entire YAML as plain text. In your target repository, go to **Code → Add file → Create new file** and paste it into `.github/workflows/apply-patch.yml`.
2. In the commit dialog, choose a new branch and start a pull request. Review and merge the setup PR so the workflow is on the default branch. If the path already exists, review what is there instead of overwriting it.
3. In the target's **Issues → Labels**, create the exact label `apply-patch` if it does not already exist.
4. Under **Settings → Actions → General → Workflow permissions**, enable **Allow GitHub Actions to create and approve pull requests** and save. Leave the default token permissions as they were. The workflow requests its own permissions and creates a PR, but never approves or merges it. If a policy blocks the setting or the workflow's permissions, this setup cannot bypass it.

Repeat this only for repositories where you want the workflow. Once it is set up, follow [the issue-to-PR steps](#turn-an-issue-into-a-pr).

## Option 2: Set up a private installer

The installer is useful if you own several target repositories. It opens a setup PR and makes sure `apply-patch` exists in a target. It does not merge, change the target's Actions settings, bypass repository rules, or replace an existing workflow with different contents. It cannot install into itself. Keep the installer private and under your personal account. Do not add collaborators who can edit its workflows or otherwise use its secret.

1. Create a **private** repository with a README. Add [the installer workflow](.github/workflows/install.yml) to `.github/workflows/install.yml` and [the target workflow template](target-workflow.yml) to `target-workflow.yml` at the root. Both files must be on the private installer's default branch.
2. In your personal GitHub account, go to **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**. Set **Resource owner** to the personal account that owns the installer and the targets. Set a short expiry and choose **Only select repositories**. Select only the target repositories you plan to install into. Do not select the installer or grant access to all repositories.
3. Grant these **repository permissions** on that token:

   | Permission | Access | Needed to |
   | --- | --- | --- |
   | Contents | Read and write | Read target files and create the setup branch and commit. |
   | Workflows | Write (or Read and write if shown with that wording) | Add the workflow YAML to the setup branch. |
   | Pull requests | Read and write | Find or open the setup PR and read or create the label. |
   | Metadata | Read | GitHub adds this automatically. |

   Leave all other permissions unset. No **Administration**, **Actions**, separate **Issues** permission, or account permissions are needed. Use a fine-grained token, not a classic token. These grants apply to the selected repositories, not just this install: someone with the token could write other files and workflow files and open PRs there, within GitHub's applicable repository rules.
4. Copy the token directly into the **private** installer repository's **Settings → Secrets and variables → Actions → New repository secret**. Name it `INSTALLER_TOKEN`. Never put the value in an issue, chat, workflow input, source file, or log. Review the installer code before adding the secret. If the token is exposed, revoke it in GitHub immediately and replace the secret.
5. In the private installer, open **Actions → Install issue-to-PR → Run workflow** as its owner. Select its default branch and enter the target's name. **Example:** `sample-app` or `your-account/sample-app`, not a URL. The installer accepts only targets with the same personal owner. The target may be public or private.
6. Open the run summary and review and merge the installation PR. The PR is opened under the token owner's GitHub identity; if branch protection requires an approving review, another eligible reviewer may need to approve it. Check the target's Actions setting in step 4 of the [direct install](#option-1-install-directly-no-token). The installer does not change that setting.

If you add another target, update the token's selected repositories or replace it with a token that selects that target. When the token expires or is revoked, new installer runs cannot make changes. Generate a fresh fine-grained token with the right selection and replace `INSTALLER_TOKEN` before the next install, or revoke the token between batches. Existing targets keep working because their patch workflow uses the target's own short-lived `GITHUB_TOKEN`, not your installer token. Updates to a hub do not change workflows already installed in targets.

## Turn an issue into a PR

1. Have your assistant, bot, or CI job post the patch in an open issue in the target repository. For a private target, the posting identity must already have access to read the repo and open issues. The installer token does not grant that access. In a public target, issues and patches are visible to everyone; never put secrets or private material in them.
2. Review the issue and patch. As the target's owner, add the `apply-patch` label yourself. That is one label action per patch; opening an issue alone does nothing. The workflow uses the issue body as it was when you added the label. For a revised patch, remove and re-add the label after reviewing the new content.
3. Open the resulting PR from the Actions run summary. Review the diff and required checks. GitHub may hold checks on a PR created by `GITHUB_TOKEN` until someone with write access approves the runs. Review before approving, especially if CI can use secrets. The workflow does not run the patched code itself, approve the PR, or merge it.

### Patch format and limits

- Put `git format-patch` output (starting with `From `), not a raw diff, in the issue body. Use exactly one patch block: four backticks followed immediately by `patch` on the opening line and four backticks on the closing line.
- The workflow applies the patch to the target's current default branch. If it no longer applies, regenerate it from the current branch and re-label. It does not open another PR for the same patch bytes on the same issue, even if the previous PR was closed.
- A patch that changes anything under `.github/workflows/` is rejected before the workflow pushes a branch. Split those changes out and make them in a separate PR from the GitHub web editor. Do not broaden or replace the patch workflow's token to work around the guard.
- If a run pushed a patch branch but did not open a PR, check the run summary, the Actions PR setting, and repository rules. Verify there is no PR and inspect the abandoned branch before deleting it and retrying. Do not delete a branch that still holds work you need.

## GitHub references

- [Create a file in the web editor](https://docs.github.com/en/repositories/working-with-files/managing-files/creating-new-files) and [manage labels](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels).
- [Create a fine-grained personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens), [store an Actions secret](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets), and [run a workflow manually](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow).
- [Repository Actions settings](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository), [the built-in `GITHUB_TOKEN` and PR checks](https://docs.github.com/en/actions/concepts/security/github_token), and [permissions for creating a label](https://docs.github.com/en/rest/issues/labels#create-a-label).
