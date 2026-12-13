---
parser: v2
auto_validation: true
primary_tag: tutorial>tutorial
tags:
  - tutorial>beginner
  - tutorial>tutorial
  - technology-platform>sap-business-technology-platform
time: 15
author_name: Thomas Jung
author_profile: https://github.com/jung-thomas
syncGroups:
  workflow:
    label: "Repository Workflow"
    values:
      - "Single-Repo (2027 Standard)"
      - "Legacy Dual-Repo (Unmigrated)"
---

# Preview on QA, Review, and Publish to Production
<!-- description -->Open a pull request to sync quiz answers and build an automated QA preview, navigate OSPO branch-protection reviews, and squash-merge to publish live on developers.sap.com.

## You will learn
- How to check whether a `sap-tutorials` repository uses the **Single-Repo (2027 Standard)** workflow or the **Legacy Dual-Repo (Unmigrated)** workflow
- How opening a pull request syncs `rules.vr` secrets to HANA (`@stored-in-ims`) and builds `/tutorials-qa/<slug>` in ~90 seconds
- How to coordinate SAP Open Source Program Office (OSPO) reviews around `sap-tutorials-bot` commits without losing approvals
- How to troubleshoot QA preview and PR check failures and publish to `/tutorials/<slug>` with **Squash and merge**

## Prerequisites
- Completed [Create and Structure a New Tutorial](authoring-create-tutorial)
- The `Tutorial.Author` role on `developers.sap.com` to open `/tutorials-qa/*` preview pages
- Git and GitHub CLI (`gh`), the GitHub web editor, or Visual Studio Code with [SAGE](https://developers.sap.com/api-docs/sage/) configured with a verified GitHub email

---

### Check your repository model and PR lifecycle {time=3m}

In the **Single-Repo Authoring Workflow** (`#1729`), your pull request **is** your QA preview, and squash-merging that single pull request publishes straight to production:

::diagram[00-single-repo-pr-flow.svg]{alt="Six-step single-repo workflow: Branch and Edit .md plus rules.vr, Open Pull Request, Bot Syncs Answers (@stored-in-ims) and Builds QA Preview (~90s), Peer Review Approval, Squash and Merge, and Live on developers.sap.com" caption="Single-repo pull request lifecycle (#1729): one PR handles answer sync, QA preview, review, and production publish" src-dark="00-single-repo-pr-flow-dark.svg"}

1. Check which workflow your target repository uses — switch the **Repository Workflow** tab below and every step in this tutorial adapts automatically:

[OPTION BEGIN [Single-Repo (2027 Standard)] sync=workflow]
Your repository is on the **Single-Repo (2027 Standard)** workflow if **any** of the following is true:
- `.github/workflows/tutorial-pr.yml` (*Tutorial PR (QA Preview & Quiz Answer Sync)*) exists in the repository.
- The companion `sap-tutorials/<topic>-Contribution` repository is **archived** (read-only).

Both `<slug>.md` and `rules.vr` live side by side in `sap-tutorials/<topic>/tutorials/<slug>/`, and **1 pull request** takes your change from QA preview to production.
[OPTION END]

[OPTION BEGIN [Legacy Dual-Repo (Unmigrated)] sync=workflow]
Your repository is still on the **Legacy Dual-Repo (Unmigrated)** workflow if `.github/workflows/tutorial-pr.yml` is absent and `sap-tutorials/<topic>-Contribution` is still active (unarchived).

You open **PR #1** against `<topic>-Contribution` (where `rules.vr` lives and self-merge is permitted) to build `/tutorials-qa/<slug>`, and once verified you open **PR #2** against the public `<topic>` repository (`<slug>.md` and images only — never `rules.vr`) to publish `/tutorials/<slug>`.
[OPTION END]

2. Keep two platform boundaries in mind before opening your pull request:

   | Guardrail | Limit / Rule | Why it matters |
   | --- | --- | --- |
   | **QA preview slug cap** | **1 to 20** changed tutorial folders under `tutorials/` per PR | Touching more than 20 slugs (or any folder with uppercase characters outside `[a-z0-9-]`) skips the QA build — split large batch updates into smaller PRs |
   | **Fork pull requests** | External forks do not receive repository secrets | Fork PRs get **no QA preview** and **no `rules.vr` answer sync**. External contributors should open Markdown-only fork PRs (never add cleartext `[x]` answers on a fork); maintainers can push the branch into the repo to trigger a preview |
   | **Git author attribution** | `git config user.email` must match a verified GitHub email | Unattributed commits trigger OSPO's extra-approval rule and require **2** reviewers instead of 1 |
   {.sortable .filterable}

### Open a pull request and let answer sync finish {time=4m}

SAP's OSPO ruleset (**Protect default branch (org-wide)**) blocks direct pushes and force-pushes to `main` across public `sap-tutorials` repositories. Always push a feature branch and open a pull request.

[OPTION BEGIN [Single-Repo (2027 Standard)] sync=workflow]
1. Stage your tutorial folder (`<slug>.md`, co-located images, and optional `rules.vr`), push your branch, and create the pull request:

   ```console
   $ git add tutorials/cap-hana-cloud-service/
   $ git commit -m "feat(tutorials): add cap-hana-cloud-service tutorial and quiz"
   $ git push -u origin feat/cap-hana-cloud-service
   $ gh pr create --base main --title "Add cap-hana-cloud-service tutorial" --body "Adds tutorial and starter rules.vr quiz."
   ```

   > [!TIP]
   > Prefer working in the browser or VS Code? On GitHub.com, click :icon[edit]{label="Edit"}, choose :ui[Create a new branch for this commit and start a pull request]{type=button}, and click :ui[Propose changes]{type=button}. In SAGE (`https://developers.sap.com/api-docs/sage/`), single-repo workspaces hydrate and save `rules.vr` answers automatically via `AuthorSageService`.

2. Watch the **Tutorial PR (QA Preview & Quiz Answer Sync)** workflow run on your pull request:
   - If your PR contains newly marked `[x]` options, a cleartext `###Match`, or a `[CODECHECK_N]` `###ReferenceSolution`, the workflow stores the secret in HANA (or stages it in `StagedRulesVrAnswers` for brand-new slugs, `#3420`).
   - Only after every sync call succeeds, `sap-tutorials-bot` pushes `chore(rules): sync quiz answers to HANA and strip cleartext (#1729)` to your PR branch, rewriting `[x]` to `[ ]` and replacing secret bodies with `@stored-in-ims`.

3. **Pull the bot commit locally before making any further edits** (or press :kbd[Mod+Shift+P] and select :menu[Git: Pull (Rebase)] in VS Code):

   ```console
   $ git pull --rebase
   Already up to date.
   ```
[OPTION END]

[OPTION BEGIN [Legacy Dual-Repo (Unmigrated)] sync=workflow]
1. Push a branch to the private `sap-tutorials/<topic>-Contribution` repository containing `<slug>.md`, images, and `rules.vr`, then open and merge your QA pull request:

   ```console
   $ git add tutorials/cap-hana-cloud-service/
   $ git commit -m "feat(tutorials): preview cap-hana-cloud-service on QA"
   $ git push -u origin feat/cap-hana-cloud-service
   $ gh pr create --base main --title "QA preview: cap-hana-cloud-service" --body "Preview on /tutorials-qa/ before public promotion."
   ```

2. Because private `*-Contribution` repositories are exempt from the OSPO second-reviewer requirement, you can merge your own QA PR immediately to trigger the `/tutorials-qa/<slug>` build (~90 seconds).
[OPTION END]

### Inspect the QA preview and troubleshoot PR checks {time=4m}

Roughly **90 seconds** after your pull request opens (or updates), `github-actions` posts or refreshes a single sticky comment on the PR with direct `/tutorials-qa/<slug>` links for every changed tutorial.

:::figure[Sticky pull request comment posted by github-actions with direct /tutorials-qa/<slug> preview links]{width=90% align=center}
![GitHub PR comment from github-actions bot linking to /tutorials-qa/<slug>](01-pr-qa-preview-comment.png)
:::

1. Click the `/tutorials-qa/<slug>` link in the PR comment (sign in with an account holding `Tutorial.Author`). Confirm the yellow **QA Preview** banner appears at the top of the rendered Horizon page:

   :::figure[Rendered QA preview page displaying the yellow QA preview banner]{width=90% align=center}
   ![Rendered /tutorials-qa/ page with yellow QA preview banner](02-qa-preview-page.png)
   :::

2. Verify your page from top to bottom using this pre-merge quality checklist (if you used QA-only reviewer notes such as `` `%% @reviewer: ... %%` `` or `` `:::qa-only[Reason]` `` from :tutorial[directive-authoring-aids], confirm reviewer questions are resolved and remove temporary notes before merging):
   - [ ] Title, summary, **You will learn**, and **Prerequisites** render cleanly without stray formatting
   - [ ] Every screenshot, SVG diagram (including dark mode via the Horizon theme toggle), and code block copy button works
   - [ ] Deterministic `[VALIDATE_N]` quizzes accept the right answer and reject distractors on `/tutorials-qa/<slug>`
   - [ ] All PR status checks (`tutorial-pr` / `tutorial-ci`) are green

> [!TROUBLESHOOT] Opening /tutorials-qa/<slug> returns HTTP 403 Forbidden
> Your account either lacks the `Tutorial.Author` role or your browser session predates the role assignment. Sign out of `developers.sap.com` and sign back in first. If `403` persists, request `Tutorial.Author` access in the **Developer Tutorial Authors** Microsoft Teams channel or email `thomas.jung@sap.com`.

> [!TROUBLESHOOT] git push is rejected as non-fast-forward
> `sap-tutorials-bot` pushed the `chore(rules): sync quiz answers to HANA and strip cleartext (#1729)` commit to your PR branch after your previous push. Run `git pull --rebase` and push again. If `rules.vr` reports a conflict, keep the sanitized `@stored-in-ims` version — your answers are already stored in HANA — and re-mark `[x]` only for questions you changed after the sync.

> [!TROUBLESHOOT] Sync & strip step fails with HTTP 409 answer_fingerprint_mismatch
> You edited a `[VALIDATE_N]` question's wording, changed its options, or renumbered/reordered steps while leaving `@stored-in-ims` in place (`#3422`). Re-mark `[x]` on the correct option(s) (or re-type the cleartext `###Match` answer) for the modified or moved question — or save via SAGE — and push again.

> [!TROUBLESHOOT] QA preview link returns 404 or no preview is built
> Wait ~90 seconds and click :icon[refresh]{label="Refresh"} in your browser while `rebuild-content-qa.yml` finishes. If the PR comment states no preview was dispatched, check that your PR touches **20 or fewer** tutorials and that every folder name under `tutorials/` uses lowercase `[a-z0-9-]` only.

### Request peer review and Squash and merge to production {time=4m}

Every public repository in `sap-tutorials` enforces OSPO branch protection:
- **At least 1 approving review** from someone other than the PR author.
- **Last-pusher approval rule:** Someone other than the person (or bot) who pushed the **most recent commit** must approve.
- **Stale reviews dismissed on push:** Any new commit pushed after an approval clears that approval, and all review conversations must be resolved before merge.

> [!IMPORTANT]
> **Request review *after* `sap-tutorials-bot` finishes committing!** If you edited quiz answers, wait ~30 seconds for `sap-tutorials-bot` to push `chore(rules): sync quiz answers to HANA and strip cleartext (#1729)` before clicking :ui[Reviewers]{type=button}. Requesting review too early means the bot's push can dismiss an early approval.

[OPTION BEGIN [Single-Repo (2027 Standard)] sync=workflow]
1. Once `sap-tutorials-bot` has committed (if applicable) and `/tutorials-qa/<slug>` looks right, click :ui[Reviewers]{type=button} on the pull request to request your repository group owner (or post the PR link in the **Developer Tutorial Authors** Microsoft Teams channel).
2. Resolve any review threads, batch any requested edits into a single commit + push so your reviewer only re-approves once, and wait for the green approval checkmark :icon[accept]{label="Approved"}.
3. Click :ui[Squash and merge]{type=button} (or run `gh pr merge --squash`):

   ```console
   $ gh pr merge --squash
   ✓ Squashed and merged pull request #42 (Add cap-hana-cloud-service tutorial)
   ```

   **Squash and merge** is the only merge method enabled on single-repo topics: it creates one clean commit on `main`, deletes the PR head branch automatically, and ensures transient cleartext `[x]` commits from the PR branch never appear on `main`.
[OPTION END]

[OPTION BEGIN [Legacy Dual-Repo (Unmigrated)] sync=workflow]
1. After verifying `/tutorials-qa/<slug>` from `<topic>-Contribution`, copy `<slug>.md` and co-located images (**excluding** `rules.vr`, which remains in `<topic>-Contribution`) onto a feature branch of the public `sap-tutorials/<topic>` repository and open your promotion pull request.
2. Request :ui[Reviewers]{type=button} from your repository group owner to satisfy OSPO branch protection (`≥ 1` approval, all threads resolved).
3. Once approved, click :ui[Squash and merge]{type=button} to publish `/tutorials/<slug>`.
[OPTION END]

> [!RESULT]
> Merging into `main` triggers `rebuild-content.yml` automatically. Within **1–2 minutes**, your tutorial is live at `https://developers.sap.com/tutorials/<slug>` (and for brand-new tutorials in single-repo topics, staged `rules.vr` answers are automatically promoted into `TutorialValidationRules`, `ValidateAnswerSpecs`, and `CodeCheckSpecs`). Open the live URL to verify the published page!

Curious how branch rules interact with quiz security? :ask[Why is Squash and merge enforced on single-repo SAP tutorial repositories?]

Next in :mission[tutorial-authoring], continue to :tutorial[authoring-update-tutorial] to learn how to refresh existing tutorials, or explore :tutorial[authoring-groups-and-missions] and :tutorial[authoring-lifecycle-and-feedback].
