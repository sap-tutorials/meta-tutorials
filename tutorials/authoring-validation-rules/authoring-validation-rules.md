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
    label: Authoring Workflow
    values:
      - Single-Repo
      - Legacy Dual-Repo
---

# Add Quizzes and Server-Side Validation (rules.vr)
<!-- description -->Add interactive single-choice, multiple-choice, exact-match, and alpha-only validation quizzes to your SAP developer tutorial while keeping every reference answer protected server-side in SAP HANA.

## You will learn
- How co-located `rules.vr` files pair with `auto_validation: true` and grade answers server-side via `POST /content/validate-rule`
- How the pull-request answer-sync workflow and SAGE's Graphical `rules.vr` Studio store reference answers in SAP HANA (`@stored-in-ims`)
- How to author all four deterministic rule types (`single-choice`, `multiple-choice`, `exact-match`, and `alpha-only`) and stack multiple questions in one step
- How to choose between deterministic quizzes, AI-graded free-text, code checks, build-time auto-authoring, capstone challenges, and executable step assertions

## Prerequisites
- Completion of :tutorial[authoring-create-tutorial] or familiarity with `parser: v2` tutorial structure
- Access to a repository in the `sap-tutorials` GitHub organization or [SAGE](https://developers.sap.com/api-docs/sage/)

---

### Understand co-located rules.vr and server-side answer sync {time=3m}

Interactive step quizzes turn passive reading into active verification and power step-completion tracking across :mission[tutorial-authoring]. Every quiz is defined in a companion `rules.vr` file and connected to your tutorial by setting `auto_validation: true` in `<slug>.md` YAML frontmatter.

1. Place `rules.vr` directly alongside your tutorial Markdown and images using the layout for your repository's workflow:

[OPTION BEGIN [Single-Repo] sync=workflow]
In migrated Single-Repo repositories (`#1729`), `rules.vr` lives in the same public `tutorials/<slug>/` folder as `<slug>.md`:

```tree
tutorials/
  authoring-validation-rules/
    ~ authoring-validation-rules.md  # sets auto_validation: true
    + rules.vr                       # co-located validation rules
    01-stored-in-ims-github.png
    02-quiz-widget-horizon.png
```
[OPTION END]
[OPTION BEGIN [Legacy Dual-Repo] sync=workflow]
In repositories not yet migrated to Single-Repo, `<slug>.md` lives in the public repository while `rules.vr` lives under the matching folder in the private `<repo>-Contribution` repository:

```tree
<repo>-Contribution/
  tutorials/
    <slug>/
      <slug>.md                      # QA copy with auto_validation: true
      + rules.vr                     # private validation rules
```
[OPTION END]

2. Review how reference answers stay completely hidden in production:
   - All deterministic quiz grading (`single-choice`, `multiple-choice`, `exact-match`, and `alpha-only`) executes **server-side** via `POST /content/validate-rule` (an anonymous, rate-limited endpoint). Reference answers are never serialized into page HTML or client-side JSON.
   - When you author a brand-new tutorial or add a question on a Pull Request branch in a Single-Repo repository, write your real cleartext answers (`[x]` on correct choice options, or cleartext text under `###Match`).
   - On PR push, `.github/workflows/tutorial-pr.yml` syncs those secrets to SAP HANA (`TutorialValidationRules`, staging them automatically for brand-new slugs until first publish, `#3420`) and commits a `sap-tutorials-bot` update replacing `[x]` with `[ ]` and reference answers with `@stored-in-ims` (`#3421`).

:::figure[Sanitized `@stored-in-ims` sentinel on GitHub `main` and the rendered Horizon quiz widget]{width=95% align=center columns=2}
![GitHub view of rules.vr showing unchecked options and the @stored-in-ims sentinel](01-stored-in-ims-github.png)
![Published Horizon tutorial step displaying an interactive server-validated quiz card](02-quiz-widget-horizon.png)
:::

> [!IMPORTANT]
> **Question fingerprint protection (`#3422`):** Stored answers in SAP HANA are bound to a normalized fingerprint of the question text and options. Whenever you reword a question, edit choice labels, reorder options, or renumber `###` steps, re-mark `[x]` or supply the cleartext `###Match` value on your PR branch (or edit directly in **SAGE** at `https://developers.sap.com/api-docs/sage/`, whose Graphical `rules.vr` Studio calls `AuthorService.hydrateRulesVr` and `AuthorService.saveRulesVrAnswers` for tutorial owners, `#3423`).

:ask[How does @stored-in-ims keep quiz answers out of GitHub main while allowing PR updates?]

Answer the Step 1 validation check below to see `POST /content/validate-rule` in action.

### Author a single-choice radio-button quiz {time=3m}

Use `single-choice` when a step has **exactly one** correct option out of three to five plausible choices. The Horizon quiz widget renders `single-choice` as a radio-button group.

1. Match `[VALIDATE_N]` to the **1-based `###` step number** in `<slug>.md`. Because this is the second `###` heading in the file, its block uses `[VALIDATE_2]`.

2. Inspect each line of a `single-choice` rule block:

:::walkthrough
```text
[VALIDATE_2]
###Rule
single-choice

###Question
Which frontmatter key activates companion `rules.vr` quiz grading for a v2 tutorial?

###Match
[ ] parser: v2
[x] auto_validation: true
[ ] quizzes: enabled
[ ] validation: server
[VALIDATE_2]
```
1. {1} Open the validation block for Step 2 (`N` counts `###` headings starting at `1`).
2. {2-3} Set `###Rule` to `single-choice` so the browser renders radio buttons.
3. {5-6} Write a focused `###Question` testing a concept taught in that step.
4. {8-12} List options under `###Match`; mark the single correct answer with `[x]` and distractors with `[ ]`.
5. {13} Close the `[VALIDATE_2]` block cleanly.
:::

3. Press :kbd[Mod+S] in your editor after adding the block, or click :ui[Save Answers]{type=button} inside SAGE's Graphical `rules.vr` Studio.

> [!HINT]
> Look at line 10 of the walkthrough above if you want to verify which YAML frontmatter flag links `<slug>.md` to `rules.vr`.

> [!SOLUTION]
> Select `auto_validation: true` in the quiz card below and click :ui[Submit Answer]{type=button}.

### Author a multiple-choice checkbox quiz {time=3m}

Use `multiple-choice` whenever learners must identify **two or more** correct statements (`#1740`). Unlike `single-choice`, the platform renders checkboxes and verifies set equality server-side: learners must select **every** `[x]` option and **zero** `[ ]` distractors.

1. Add a `[VALIDATE_N]` block with `###Rule` set to `multiple-choice` and mark each required option with `[x]`:

```text
[VALIDATE_3]
###Rule
multiple-choice

###Question
Which two actions happen automatically when you push cleartext `[x]` answers on a Single-Repo Pull Request branch?

###Match
[x] The PR workflow stores or stages the secret answers in SAP HANA
[ ] Reference answers are embedded into the public HTML page source
[x] `sap-tutorials-bot` rewrites options to `[ ]` with `@stored-in-ims` on the PR branch
[ ] The Pull Request is merged to `main` without human review
[VALIDATE_3]
```

2. Signal clearly in your question stem how many items apply (for example, *"Which two..."* or *"Select all statements that..."*) so learners know multiple checkboxes are expected.

> [!TIP]
> Both lowercase `[x]` and uppercase `[X]` are recognized by the parser, and empty brackets `[]` are normalized alongside `[ ]`. Stick to `[x]` and `[ ]` for clean diffs.

Test the multi-select checkbox widget below by selecting both true statements.

### Combine exact-match text checks and multiple questions per step {time=3m}

Use `exact-match` when learners should enter a specific HTTP status code, JSON key, CLI subcommand, or configuration value from their own environment. The server trims leading/trailing whitespace and compares values **case-insensitively**.

You can also place **more than one `[VALIDATE_N]` block on the same step** (`#2514`). The parser assigns `validate-N` to the first block, `validate-N-1` to the second, `validate-N-2` to the third, and requires all of them to pass before marking Step `N` complete.

1. Author two consecutive `[VALIDATE_4]` blocks in `rules.vr` for Step 4:

```text
[VALIDATE_4]
###Rule
exact-match

###Question
Which anonymous server-side endpoint (`METHOD /path`) evaluates deterministic quiz answers?

###Match
POST /content/validate-rule
[VALIDATE_4]

[VALIDATE_4]
###Rule
exact-match

###Question
What ID does the parser assign to the second `[VALIDATE_4]` block on Step 4?

###Match
validate-4-1
[VALIDATE_4]
```

> [!NOTE]
> Never use the literal string `@stored-in-ims` as the expected answer of a text question — `@stored-in-ims` is the reserved parser sentinel telling the sync workflow to look up an already-stored answer in SAP HANA.

> [!RESULT]
> Step 4 below renders **two independent validation cards** (`validate-4` and `validate-4-1`). Entering `post /content/validate-rule` with surrounding spaces still passes the first check because `exact-match` trims whitespace and ignores letter case.

Complete both text inputs below to validate Step 4.

### Normalize CLI tokens and expressions with alpha-only {time=2m}

Sometimes learners copy a CLI flag, annotation, or key-value snippet with extra spaces, quotes, hyphens, or punctuation — for example writing `@requires: "authenticated-user"` instead of `@requires: 'authenticated-user'`. The `alpha-only` rule strips **all non-alphanumeric characters** and lowercases both sides before comparing on the server.

1. Use `alpha-only` when punctuation and spacing are formatting noise rather than the concept being tested:

```text
[VALIDATE_5]
###Rule
alpha-only

###Question
Enter the CAP service annotation that restricts an endpoint to signed-in users (quotes and spacing are ignored).

###Match
@requires: 'authenticated-user'
[VALIDATE_5]
```

2. Compare how `exact-match` and `alpha-only` evaluate learner input:
   - **`exact-match`:** `@requires: 'authenticated-user'` requires matching punctuation and single quotes (only outer whitespace and case vary).
   - **`alpha-only`:** `@requires: 'authenticated-user'`, `@requires:"authenticated-user"`, and `requires authenticated user` all normalize to `requiresauthenticateduser` and pass!

> [!NOTE]
> Avoid `alpha-only` when punctuation carries meaning (for example distinguishing `/mcp-pat` from `/mcp` or `>=` from `>`). Use `exact-match` in those cases instead.

Try entering `@requires: "authenticated-user"` (with single quotes, double quotes, or extra spaces) in the Step 5 quiz below.

### Choose the right validation mechanism and retest progress {time=2m}

Beyond the four deterministic rules you just practiced, `rules.vr` supports AI-graded free-text answers, pasted/uploaded code grading, build-time quiz synthesis, interactive capstone challenges, and machine-executable step assertions. Use the filterable matrix below to pick the right tool for every tutorial step:

| Capability | Marker in `rules.vr` | Execution & Storage | Best For & Deep-Dive Guide |
|---|---|---|---|
| Single-answer radio quiz | `[VALIDATE_N]` + `###Rule` = `single-choice` | Server-side deterministic (`POST /content/validate-rule`) | Checking conceptual understanding with 1 correct option |
| Multi-answer checkbox quiz | `[VALIDATE_N]` + `###Rule` = `multiple-choice` | Server-side deterministic (`POST /content/validate-rule`) | Verifying 2+ required properties or outcomes (`#1740`) |
| Exact token / value check | `[VALIDATE_N]` + `###Rule` = `exact-match` | Server-side deterministic (`POST /content/validate-rule`) | Status codes, slugs, CLI output tokens, JSON values |
| Punctuation-tolerant token check | `[VALIDATE_N]` + `###Rule` = `alpha-only` | Server-side deterministic (`POST /content/validate-rule`) | Annotations, expressions, or CLI flags with flexible quotes/spaces |
| AI-graded open-ended explanation | `[VALIDATE_N]` + `###Rule` = `exact-match` + `###Grading` = `ai-judged` (+ optional `[GRADING_CONTEXT]`) | Server-side SAP AI Core (`POST /api/validate-answer`, `ValidateAnswerSpecs`) | Short conceptual explanations in the learner's own words — see :tutorial[use-validate-to-ai-grade-free-text-answers] |
| AI-graded learner source code | `[CODECHECK_N]` (`###Goal`, `###Language`, `###ReferenceSolution`, optional `###Files`) | Server-side SAP AI Core (`POST /api/codecheck`, `CodeCheckSpecs`) | Reviewing CDS, JS/TS, ABAP, or SQL code — see :tutorial[use-codecheck-to-ai-grade-reader-code] |
| Build-time AI quiz synthesis | `[AUTOAUTHOR_N]`, `[AUTOAUTHOR_ALL]`, or `[AUTOAUTHOR_VIDEO_N url=...]` | Synthesized at build time (hand-authored `[VALIDATE_N]` always wins) | Filling unquizzed steps or YouTube transcripts — see :tutorial[use-autoauthor-to-generate-quiz-questions] |
| Capstone / step challenge widget | `[CHALLENGE_CAPSTONE]` or `[CHALLENGE_N]` | Opt-in interactive multi-part challenge widget (`#2441`, previewable in SAGE) | End-of-tutorial synthesis challenges |
| Executable CLI / HTTP / file check | `[ASSERT_N]` (`###Type`: `cmd` \| `http` \| `file`) | Compiled into downloadable `verify.sh` in `/content/tutorials/<slug>/skill` | Agentic and local CLI verification of project state |
{.sortable .filterable}

> [!WARNING]
> **Retired v1 validation rules:** Legacy rule types `exact-match-precise`, `regex-substring`, `regex-with-id-exact-match`, and `http-status-check` are **retired** — do not use them in new or refreshed tutorials. Use `###Grading: ai-judged` (see :tutorial[use-validate-to-ai-grade-free-text-answers]) for pattern or open-ended text evaluation, and use `[ASSERT_N]` with `###Type` set to `http` for HTTP status and payload checks. Existing legacy `regex` and `regex-begins-with` blocks are automatically routed to the server-side AI grader.

When testing your quizzes on `/tutorials-qa/<slug>` or `/tutorials/<slug>`, you can reset your recorded step completions at any time:

1. On the tutorial page header, click the :icon[reset]{label="Reset Progress"} :ui[Reset Progress]{type=button} control, or manage completions from your learner profile at `/me`.
2. If you are testing from an AI coding agent connected to the SAP Developers MCP server, invoke the `reset_tutorial_progress` tool with your tutorial `slug` to clear completion state in one command:

```console
$ git pull --rebase
Updating a1b2c3d..e4f5g6h
Fast-forward
 tutorials/authoring-validation-rules/rules.vr | 6 +++---
 1 file changed, 3 insertions(+), 3 deletions(-)
```

> [!TROUBLESHOOT] Git push rejected on my PR branch after editing rules.vr
> After you push cleartext `[x]` or `###Match` answers to a Single-Repo PR, `sap-tutorials-bot` commits the sanitized `@stored-in-ims` rewrite back to your branch within seconds. Run `git pull --rebase` before pushing additional commits so your local branch includes the bot's commit. Need help? Reach out in the **Developer Tutorial Authors** Microsoft Teams channel, contact your Repo Group Owner, or email `thomas.jung@sap.com`.

Run through this final pre-PR checklist before opening your pull request (see :tutorial[authoring-publish-tutorial]):

- [ ] `auto_validation: true` is set in `<slug>.md` YAML frontmatter
- [ ] Every `[VALIDATE_N]` number matches its 1-based `###` step heading
- [ ] New or edited questions include cleartext `[x]` or `###Match` answers so the PR workflow can sync them to SAP HANA
- [ ] No retired rule names (`exact-match-precise`, `regex-substring`, `regex-with-id-exact-match`, `http-status-check`) appear in `rules.vr`
