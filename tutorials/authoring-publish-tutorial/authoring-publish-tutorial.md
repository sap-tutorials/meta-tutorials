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
---

# Preview on QA, Review, and Publish to Production
<!-- description -->Open a pull request to sync quiz answers and build an automated QA preview, navigate OSPO branch-protection reviews, and squash-merge to publish live on developers.sap.com.

## You will learn
- How the **Single-Repo Authoring Workflow** takes a tutorial from a feature branch to QA preview and production in one pull request
- How opening a pull request syncs `rules.vr` secrets to HANA (`@stored-in-ims`) and builds `/tutorials-qa/<slug>` in ~90 seconds
- How to coordinate SAP Open Source Program Office (OSPO) reviews around `sap-tutorials-bot` commits without losing approvals
- How to troubleshoot QA preview and PR check failures and publish to `/tutorials/<slug>` with **Squash and merge**

## Prerequisites
- Completed [Create and Structure a New Tutorial](authoring-create-tutorial)
- The `Tutorial.Author` role on `developers.sap.com` to open `/tutorials-qa/*` preview pages
- Git and GitHub CLI (`gh`), the GitHub web editor, or Visual Studio Code with [SAGE](https://developers.sap.com/api-docs/sage/) configured with a verified GitHub email

---

### Understand the single-repo pull request lifecycle {time=3m}

In the **Single-Repo Authoring Workflow**, your pull request **is** your QA preview, and squash-merging that single pull request publishes straight to production:

::diagram[00-single-repo-pr-flow.svg]{alt="Six-step single-repo workflow: Branch and Edit .md plus rules.vr, Open Pull Request, Bot Syncs Answers (@stored-in-ims) and Builds QA Preview (~90s), Peer Review Approval, Squash and Merge, and Live on developers.sap.com" caption="Single-repo pull request lifecycle: one PR handles answer sync, QA preview, review, and production publish" src-dark="00-single-repo-pr-flow-dark.svg"}

1. Both `<slug>.md`, co-located images, and optional `rules.vr` live side by side inside `sap-tutorials/<topic>/tutorials/<slug>/`, and `.github/workflows/tutorial-pr.yml` runs automatically whenever your pull request opens or updates.

2. Keep three platform guardrails in mind before opening your pull request:

   | Guardrail | Limit / Rule | Why it matters |
   | --- | --- | --- |
   | **QA preview slug cap** | **1 to 20** changed tutorial folders under `tutorials/` per PR | Touching more than 20 slugs (or any folder with uppercase characters outside `[a-z0-9-]`) skips the QA build — split large batch updates into smaller PRs |
   | **Branches & Git worktrees (no forks)** | Same-repo branches (`sap-tutorials/<topic>`) required for secrets | SAP-internal authors should **not use forks** — use same-repo branches or **Git worktrees** (ideal for parallel authoring and parallel AI agents). Fork PRs get **no QA preview** and **no `rules.vr` answer sync**, and the automated **`Fork PR Guard`** check fails any fork PR containing cleartext `[x]`, `###Match`, or `###ReferenceSolution` answers. External contributors without write access should submit Markdown-only fork PRs; maintainers can push a fork branch into the repo to preview |
   | **Git author attribution** | `git config user.email` must match a verified GitHub email | Unattributed commits trigger OSPO's extra-approval rule and require **2** reviewers instead of 1 |
   {.sortable .filterable}

### Open a pull request and let answer sync finish {time=4m}

SAP's OSPO ruleset (**Protect default branch (org-wide)**) blocks direct pushes and force-pushes to `main` across public `sap-tutorials` repositories. Always push a feature branch and open a pull request.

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
   - If your PR contains newly marked `[x]` options, a cleartext `###Match`, or a `[CODECHECK_N]` `###ReferenceSolution`, the workflow stores the secret in HANA (or stages it in `StagedRulesVrAnswers` for brand-new slugs).
   - Only after every sync call succeeds, `sap-tutorials-bot` pushes a quiz-answer sync commit (`chore(rules): sync quiz answers to HANA and strip cleartext`) to your PR branch, rewriting `[x]` to `[ ]` and replacing secret bodies with `@stored-in-ims`.

3. **Pull the bot commit locally before making any further edits** (or press :kbd[Mod+Shift+P] and select :menu[Git: Pull (Rebase)] in VS Code):

   ```console
   $ git pull --rebase
   Already up to date.
   ```

### Inspect the QA preview and troubleshoot PR checks {time=4m}

Roughly **90 seconds** after your pull request opens (or updates), `github-actions` posts or refreshes a single sticky comment on the PR with direct `/tutorials-qa/<slug>` links for every changed tutorial.

:::figure[Sticky pull request comment posted by github-actions with direct /tutorials-qa/<slug> preview links]{width=90% align=center}
![GitHub PR comment from github-actions bot linking to /tutorials-qa/<slug>](01-pr-preview-bot-comment.png)
:::

1. Click the `/tutorials-qa/<slug>` link in the PR comment (sign in with an account holding `Tutorial.Author`). Confirm the yellow **QA Preview** banner appears at the top of the rendered Horizon page:

   :::figure[Rendered QA preview page displaying the yellow QA preview banner]{width=90% align=center}
   ![Rendered /tutorials-qa/ page with yellow QA preview banner](02-qa-preview-banner-page.png)
   :::

2. Verify your page from top to bottom using this pre-merge quality checklist (if you used QA-only reviewer notes such as `%% @reviewer: ... %%` or `:::qa-only[Reason]` from :tutorial[directive-authoring-aids], confirm reviewer questions are resolved and remove temporary notes before merging):
   - [ ] Title, summary, **You will learn**, and **Prerequisites** render cleanly without stray formatting
   - [ ] Every screenshot, SVG diagram (including dark mode via the Horizon theme toggle), and code block copy button works
   - [ ] Deterministic `[VALIDATE_N]` quizzes accept the right answer and reject distractors on `/tutorials-qa/<slug>`
   - [ ] All PR status checks (`tutorial-pr` / `tutorial-ci`) are green

> [!TROUBLESHOOT] Opening /tutorials-qa/<slug> returns HTTP 403 Forbidden
> Your account either lacks the `Tutorial.Author` role or your browser session predates the role assignment. Sign out of `developers.sap.com` and sign back in first. If `403` persists, request `Tutorial.Author` access in the **Developer Tutorial Authors** Microsoft Teams channel or email `thomas.jung@sap.com`.

> [!TROUBLESHOOT] git push is rejected as non-fast-forward
> `sap-tutorials-bot` pushed its `chore(rules): sync quiz answers to HANA and strip cleartext` commit to your PR branch after your previous push. Run `git pull --rebase` and push again. If `rules.vr` reports a conflict, keep the sanitized `@stored-in-ims` version — your answers are already stored in HANA — and re-mark `[x]` only for questions you changed after the sync.

> [!TROUBLESHOOT] Sync & strip step fails with HTTP 409 answer_fingerprint_mismatch
> You edited a `[VALIDATE_N]` question's wording, changed its options, or renumbered/reordered steps while leaving `@stored-in-ims` in place. Re-mark `[x]` on the correct option(s) (or re-type the cleartext `###Match` answer) for the modified or moved question — or save via SAGE — and push again.

> [!TROUBLESHOOT] QA preview link returns 404 or no preview is built
> Wait ~90 seconds and click :icon[refresh]{label="Refresh"} in your browser while `rebuild-content-qa.yml` finishes. If no QA comment appears at all, verify you opened the PR from a branch (or Git worktree) inside `sap-tutorials/<topic>` rather than a personal fork. If the PR comment states no preview was dispatched, check that your PR touches **20 or fewer** tutorials and that every folder name under `tutorials/` uses lowercase `[a-z0-9-]` only.

> [!TROUBLESHOOT] Fork PR Guard (Block Cleartext rules.vr) fails on my pull request
> Fork pull requests cannot access repository secrets to sync quiz answers to HANA or strip cleartext before merge, so `Fork PR Guard` blocks cleartext `[x]`, `###Match`, and `###ReferenceSolution` values. If you have write access, push a branch (or Git worktree) directly to `sap-tutorials/<topic>` and open your PR there instead of from a fork. If you are an external contributor without write access, leave `rules.vr` sanitized (`@stored-in-ims` / `[ ]`) and submit Markdown-only edits.

### Request peer review and Squash and merge to production {time=4m}

Every public repository in `sap-tutorials` enforces OSPO branch protection:
- **At least 1 approving review** from someone other than the PR author.
- **Last-pusher approval rule:** Someone other than the person (or bot) who pushed the **most recent commit** must approve.
- **Stale reviews dismissed on push:** Any new commit pushed after an approval clears that approval, and all review conversations must be resolved before merge.

> [!IMPORTANT]
> **Request review *after* `sap-tutorials-bot` finishes committing!** If you edited quiz answers, wait ~30 seconds for `sap-tutorials-bot` to push its quiz-answer sync commit before clicking :ui[Reviewers]{type=button}. Requesting review too early means the bot's push can dismiss an early approval.

1. Once `sap-tutorials-bot` has committed (if applicable) and `/tutorials-qa/<slug>` looks right, click :ui[Reviewers]{type=button} on the pull request to request your repository group owner (or post the PR link in the **Developer Tutorial Authors** Microsoft Teams channel).
2. Resolve any review threads, batch any requested edits into a single commit + push so your reviewer only re-approves once, and wait for the green approval checkmark :icon[accept]{label="Approved"}.
3. Click :ui[Squash and merge]{type=button} (or run `gh pr merge --squash`):

   ```console
   $ gh pr merge --squash
   ✓ Squashed and merged pull request #42 (Add cap-hana-cloud-service tutorial)
   ```

   **Squash and merge** is the only merge method enabled on single-repo topics: it creates one clean commit on `main`, deletes the PR head branch automatically, and ensures transient cleartext `[x]` commits from the PR branch never appear on `main`.

> [!RESULT]
> Merging into `main` triggers `rebuild-content.yml` automatically. Within **1–2 minutes**, your tutorial is live at `https://developers.sap.com/tutorials/<slug>` (and for brand-new tutorials in single-repo topics, staged `rules.vr` answers are automatically promoted into `TutorialValidationRules`, `ValidateAnswerSpecs`, and `CodeCheckSpecs`). Open the live URL to verify the published page!

Curious how branch rules interact with quiz security? :ask[Why is Squash and merge enforced on single-repo SAP tutorial repositories?]

Next in :mission[tutorial-authoring], continue to :tutorial[authoring-update-tutorial] to learn how to refresh existing tutorials, or explore :tutorial[authoring-groups-and-missions] and :tutorial[authoring-lifecycle-and-feedback].
