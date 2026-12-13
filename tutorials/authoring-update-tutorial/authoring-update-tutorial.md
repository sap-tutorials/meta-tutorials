---
parser: v2
auto_validation: true
primary_tag: tutorial>tutorial
tags:
  - tutorial>beginner
  - tutorial>tutorial
  - technology-platform>sap-business-technology-platform
time: 20
author_name: Thomas Jung
author_profile: https://github.com/jung-thomas
testedWith:
  "@sap/cds": "10.x"
  node: "22"
syncGroups:
  workflow:
    label: "Repository Workflow"
    values:
      - "Single-Repo (2027 Standard)"
      - "Legacy Dual-Repo (Unmigrated)"
---

# Update, Modernize, and Rename Existing Tutorials
<!-- description -->Branch safely on migrated repositories, maintain server-stored rules.vr quizzes under fingerprint protection, refresh deprecated CLI commands for CAP 10 and Node.js 22, and apply approved SAP product and service name changes.

## You will learn
- How to clone and branch cleanly after `#1729` single-repo history compaction without hitting unrelated-history Git errors
- When to leave `@stored-in-ims` untouched in `rules.vr` versus re-marking `[x]` or supplying cleartext `###Match` under `#3422` fingerprint and step-order protection
- How to upgrade deprecated `cf`, `cds`, and `npm` CLI commands, modernize CAP 10 / Node.js 22 instructions, and declare `testedWith` frontmatter
- How to apply the 27 approved Tranche 1 & 2 SAP product and service name changes (**SAP Business AI Platform** and lowercase **on SAP platform**) using SAGE Quick Fixes and SAP Naming Center tools (`#3384`)

## Prerequisites
- Completed [Create and Structure a New Tutorial](authoring-create-tutorial) and [Preview on QA, Review, and Publish to Production](authoring-publish-tutorial)
- Visual Studio Code with the [SAP Authoring & Governance Extension (SAGE)](https://developers.sap.com/api-docs/sage/) installed
- Git and a GitHub account with access to a repository in the [sap-tutorials](https://github.com/sap-tutorials) organization

---

### Start from a fresh clone and branch safely {time=4m}

When a topic repository migrates to the **Single-Repo Authoring Workflow** (`#1729`), the migration compacts Git history into a single clean baseline commit (and renames `master` to `main` on older repos) while preserving all historical author/contributor credits and creation dates in the platform database (`TutorialContributors` and `TutorialMeta`).

[OPTION BEGIN [Single-Repo (2027 Standard)] sync=workflow]
1. **One-time setup per migrated repo:** If your local clone predates the repository's `#1729` migration, replace it once with a fresh clone from `github.com/sap-tutorials/<repo>`, then create a feature branch from `origin/main`:

   ```console
   $ git clone https://github.com/sap-tutorials/cloud-application-programming.git
   $ cd cloud-application-programming
   $ git switch main && git pull --ff-only
   $ git switch -c refresh/cap-hana-cloud-service
   ```

2. Optionally check the live tutorial's signed provenance and freshness confidence (`high`, `medium`, `low`, or `unknown`) before starting your audit:

   ```console
   $ curl -fsSL "https://developers.sap.com/content/tutorials/cap-hana-cloud-service/provenance" | jq '{confidence, testedWith}'
   ```
[OPTION END]

[OPTION BEGIN [Legacy Dual-Repo (Unmigrated)] sync=workflow]
1. Sync both `<topic>-Contribution` (QA + `rules.vr`) and `<topic>` (public production) before branching so your edits start from the latest baseline:

   ```console
   $ cd cloud-application-programming-Contribution
   $ git switch main && git pull --ff-only
   $ git switch -c refresh/cap-hana-cloud-service
   ```

2. Edit `<slug>.md` and `rules.vr` in `<topic>-Contribution` first to preview on `/tutorials-qa/<slug>`, then mirror `<slug>.md` (and any updated images) to the public `<topic>` repository once verified.
[OPTION END]

> [!TROUBLESHOOT] git pull fails with fatal: refusing to merge unrelated histories
> You are pulling into a local clone created before the repository's `#1729` history compaction. Copy any uncommitted files to a temporary folder outside the repo, delete the old clone directory, run a fresh `git clone https://github.com/sap-tutorials/<repo>.git`, and re-apply your changes on a new branch off `main`. You only need to re-clone once per migrated repository.

> [!NOTE]
> If an older tutorial covers a decommissioned feature rather than something worth refreshing, retire it cleanly instead — see :tutorial[authoring-retire-tutorial] and :tutorial[authoring-lifecycle-and-feedback].

### Update rules.vr safely under fingerprint protection {time=5m}

On `main` in a migrated repository, `tutorials/<slug>/rules.vr` never exposes secret answers: choice options are all `[ ]` beneath `@stored-in-ims`, and text answers plus `[CODECHECK_N]` `###ReferenceSolution` blocks carry `@stored-in-ims` (`#3421`).

To guarantee a stored answer never silently attaches to a reworded or renumbered question, the platform enforces **Fingerprint & Step-Order Protection (`#3422`)** against `(ruleType, questionText, options)` at `(stepNumber, questionId)`:

| Change you are making | What to do in `rules.vr` |
| --- | --- |
| Editing **only `<slug>.md` prose or code** without adding, deleting, or reordering `###` steps | Leave `rules.vr` (`[ ]` + `@stored-in-ims`) completely untouched |
| Editing **only `###Goal` or `###Hints`** inside a `[CODECHECK_N]` block | Leave `###ReferenceSolution` as `@stored-in-ims` — the stored solution in `CodeCheckSpecs` is preserved |
| Changing **`###Question` wording** or **option text/order** on a `[VALIDATE_N]` block | **Re-mark `[x]`** on all correct option(s) (or replace `@stored-in-ims` with the cleartext `###Match` answer) |
| Adding, deleting, or reordering **`###` steps** so `[VALIDATE_N]` step numbers change (or reordering questions inside a step) | Update `[VALIDATE_N]` step numbers **and** re-mark `[x]` / re-supply cleartext `###Match` on every moved question |
{.sortable .filterable}

1. **Fastest workflow in SAGE (`#3423`):** Open the tutorial in Visual Studio Code with [SAGE](https://developers.sap.com/api-docs/sage/). If you own the tutorial, SAGE calls `AuthorSageService.hydrateRulesVr` to display your live `[x]`, `###Match`, and `###ReferenceSolution` values in the editor, and `saveRulesVrAnswers` stores updates to HANA while writing the sanitized `@stored-in-ims` file to disk automatically (see :tutorial[sage-agentic-authoring-and-studios] and :tutorial[authoring-validation-rules]).
2. **Editing `rules.vr` directly in Git or GitHub Web UI:** Whenever you update a question's wording (for instance, applying an SAP product rename inside a quiz!), mark `[x]` on the correct option(s) in the same commit so `tutorial-pr.yml` syncs the updated fingerprint cleanly:

   ```diff
    [VALIDATE_2]
    ###Rule
    single-choice

    ###Question
   -Which runtime hosts your CAP service on SAP BTP, Cloud Foundry runtime?
   +Which runtime hosts your CAP service on Cloud Foundry runtime on SAP platform?

    ###Match
   -@stored-in-ims
    [ ] ABAP environment
   -[ ] Cloud Foundry runtime
   +[x] Cloud Foundry runtime on SAP platform
    [ ] Static file server
    [VALIDATE_2]
   ```

> [!WARNING]
> For a `multiple-choice` question, always mark **every** correct option `[x]` when updating the block — the set of `[x]` options replaces the stored answer set in HANA. Leaving `@stored-in-ims` in place after editing question text, options, or `[VALIDATE_N]` step numbers fails the PR check with `HTTP 409 answer_fingerprint_mismatch`.

### Refresh deprecated CLI flags, CAP 10 patterns, and testedWith {time=6m}

Outdated CLI flags and unverified framework versions are the top cause of learner friction. Whenever you touch an existing tutorial, audit its shell commands, runtime assumptions, and `testedWith` metadata.

1. Add or update `testedWith` in YAML frontmatter (and use `:since[CAP 10]` inline badges where helpful, such as :since[CAP 10]) so learners and the platform freshness detector know which versions you verified:

   ```yaml
   testedWith:
     "@sap/cds": "10.x"
     node: "22" # [!code ++]
   ```

2. Replace removed Cloud Foundry CLI v8, CAP CLI, and `npm` flags across your steps:
   - **Cloud Foundry CLI v8 route flags:** `--hostname`, `--no-hostname`, and `--no-route` were removed from `cf push` (and `--hostname` was removed from `cf map-route` and `cf create-route`). Declare `routes:` or `no-route: true` inside `manifest.yml` instead:

   ```yaml
   applications:
     - name: bookshop-srv
       memory: 256M
       routes: # [!code ++]
         - route: bookshop-srv.cfapps.eu10-005.hana.ondemand.com # [!code ++]
   ```

   - **CAP & Node.js CLI commands:** Install the `cds` CLI from `@sap/cds-dk` (not `@sap/cds`, which is the runtime library), use `cds watch` for local development instead of removed `cds serve --in-memory` or legacy `cds run`, and omit `--save` on `npm install`:

   ```diff
   -npm install -g @sap/cds
   +npm install -g @sap/cds-dk
   -npm install --save express
   +npm install express
   -cds serve --in-memory
   +cds watch
   ```

   Run your verified commands inside clean `console` fences so learners copy only executable commands with prompts stripped automatically:

   ```console
   $ cds init bookshop && cd bookshop
   $ cds watch
   [cds] - server listening on { url: 'http://localhost:4004' }
   $ cf push
   ```

3. For CAP tutorials, verify **CAP 10** and **Node.js 22 LTS** compatibility:
   - Require **Node.js 22 LTS** (or 24 LTS); native `node:sqlite` replaces `better-sqlite3` for local in-memory tests.
   - Delete instructions configuring obsolete CAP flags (`service_level_restrictions`, `consistent_params`, `compat_save_drafts`, `compat_assert_not_null`, `calc_elements`), which are unconditional in CAP 10.
   - Update `@assert.notNull` error assertions from `ASSERT_MANDATORY` to `ASSERT_NOT_NULL`, and note that CAP 10 Java Application Services expose OData V2, OData V4, and OData X4 by default (requiring `@rest` or `@hcql` when non-OData protocols are needed).
   - Upgrade plain bold UI instructions and raw shortcuts to `:ui[...]`, `:menu[...]`, `:kbd[Mod+...]`, and `:icon[...]` directives (see :tutorial[directive-ui-instructions] and :tutorial[directive-code-blocks]).

   :::figure[Rendered Horizon tutorial demonstrating CLI freshness badges and authoring review aids]{width=90% align=center}
   ![Rendered Horizon tutorial demonstrating CLI freshness and review aids](01-authoring-aids-horizon.png)
   :::

### Apply SAP product and service name changes (Tranches 1 & 2) {time=5m}

All **27 SAP product and service name changes** across **Tranche 1 (16 entries)** and **Tranche 2 (11 entries)** are approved and live (`#3384`). Update titles, summaries, prerequisites, body prose, link labels, captions, alt text, and `rules.vr` quiz wording whenever you maintain a tutorial.

1. Follow four core editorial rules from the SAP Naming Center guidance:
   - **Full name at first mention, permitted short forms afterward:** Write the approved full name on first mention in body text, then use the entry's approved short form on subsequent mentions.
   - **Keep lowercase `on SAP platform` where specified:** Parent guides use **SAP Business AI Platform** (such as **SAP Business AI Platform Developer's Guide** and **SAP Business AI Platform Administration Guide**), whereas individual runtime and service names deliberately use **on SAP platform** with lowercase **platform**. Never substitute *SAP Business AI Platform* inside an *on SAP platform* service name!
   - **Never invent unapproved abbreviations:** Avoid forms such as `CF runtime`, `CFR`, `CFE`, `SAP ANS`, `PSQL`, `KRS`, `OSS`, or `OA 2.0`. Spell out **Model Context Protocol** early when referencing **MCP server for SAP platform**, and note that **SAP HANA service on SAP platform** does **not** rename **SAP HANA** or **SAP HANA Cloud**.
   - **Preserve working technical identifiers and literal UI labels:** Never break URLs, tutorial slugs/filenames, GitHub repository names, npm/Maven packages, CLI commands, or service-broker plan names. If a cockpit tile still displays an older label on screen, keep the literal `:ui[...]` label the learner must click and explain the updated product name in surrounding prose.

2. Filter or sort this quick-reference table of high-frequency Tranche 1 & Tranche 2 renames while editing:

   | Previous name | Approved first-mention name | Permitted subsequent short form | Key guardrail |
   | --- | --- | --- | --- |
   | SAP BTP, Cloud Foundry runtime | **Cloud Foundry runtime on SAP platform** | `Cloud Foundry runtime` (lowercase `runtime`) | No `SAP` prefix, `CF runtime`, or `CFR` |
   | SAP BTP, Cloud Foundry environment | **Cloud Foundry environment on SAP platform** | `Cloud Foundry environment` or `environment` | Place `environment` directly after Cloud Foundry; never `CFE` |
   | SAP BTP, Kyma runtime | **Kyma runtime on SAP platform** | `Kyma runtime` (UI tile: `Kyma Runtime`) | Omit `service`; no `SAP` prefix or `KRS` |
   | PostgreSQL on SAP BTP | **PostgreSQL service on SAP platform** (base name: **PostgreSQL on SAP platform**) | `PostgreSQL service`, `PostgreSQL`, or `service` | Include `service` at first mention; never `PSQL` |
   | PostgreSQL on SAP BTP, hyperscaler option | **PostgreSQL on SAP platform, hyperscaler option** | `hyperscaler option` or `option` | Full name deliberately omits `service`; no `SAP` prefix |
   | Redis on SAP BTP | **Redis service on SAP platform** | `Redis service`, `Redis`, or `service` | No `SAP` prefix or `RS` |
   | Object Store on SAP BTP | **Object Store service on SAP platform** | `Object Store service` or `service` | No `SAP` prefix or `OSS` |
   | OAuth 2.0 on SAP BTP | **OAuth 2.0 service on SAP platform** | `OAuth 2.0 service` or `service` | No `SAP` prefix or `OA 2.0` |
   | SAP Alert Notification service for SAP BTP | **SAP alert notification service on SAP platform** | `alert notification service` or `service` | Lowercase `alert notification service`; never `SAP ANS` |
   | SAP Application Logging service for SAP BTP | **SAP Application Logging service on SAP platform** | `application logging service` or `service` | Keep `service`; never `SAP ALS` |
   | SAP HANA service for SAP BTP | **SAP HANA service on SAP platform** | `service` after first mention | Does **not** rename SAP HANA or SAP HANA Cloud |
   | MCP server for SAP BTP administration | **MCP server for SAP platform** | `MCP server` or `server` | Spell out **Model Context Protocol** early |
   | SAP BTP Developer's Guide | **SAP Business AI Platform Developer's Guide** | `developer's guide` or `guide` | Keep the apostrophe; never `SAP BAIP DG` |
   | SAP BTP Administrator's Guide | **SAP Business AI Platform Administration Guide** | `administration guide` or `guide` | Never `SAP BAIP Admin Guide` |
   {.sortable .filterable}

3. Audit and apply renames in seconds with platform naming tools (`#3384`):
   - **SAGE 1-Click Quick Fixes in VS Code:** SAGE highlights outdated product names in prose (automatically skipping fenced code blocks and URLs). Place your cursor on a highlighted span, press :kbd[Mod+.] (or click :icon[lightbulb]{label="Quick Fix"}), and choose :ui[Replace with approved SAP name]{type=button}.
   - **SAGE Chat & `AuthorService` audit:** Invoke `#sage_check_product_naming` in VS Code Chat (powered by `AuthorService.auditMarkdownNaming` and `lookupNaming`) to scan an entire tutorial file and receive first-mention vs. subsequent-mention guidance.
   - **Public MCP lookup:** In any MCP-connected agent, call `lookup_sap_term` on `/mcp/search` (or inspect `GET /build/glossary`) to resolve historical names to their current SAP Naming Center entry. Need a quick check right now? :ask[What is the current approved name for SAP BTP, Cloud Foundry runtime?]

4. Complete your update checklist before opening a pull request (:tutorial[authoring-publish-tutorial]):
   - [ ] Started from a clean post-migration clone and branched from `origin/main`
   - [ ] Updated `testedWith` frontmatter and replaced any deprecated `cf`, `cds`, or `npm` flags
   - [ ] Applied Tranche 1 & 2 full names at first mention (`on SAP platform` lowercase) while preserving URLs, slugs, commands, and literal UI labels
   - [ ] Re-marked `[x]` or cleartext `###Match` on any `[VALIDATE_N]` question whose wording, options, or step number changed (`#3422`)

> [!RESULT]
> Your refreshed tutorial passes technical freshness, CLI lint, `rules.vr` fingerprint validation, and SAP Naming Center review — ready to preview on `/tutorials-qa/<slug>` and Squash and merge in :mission[tutorial-authoring]! For help with edge-case naming variants or repository migrations, ask in the **Developer Tutorial Authors** Microsoft Teams channel or email `thomas.jung@sap.com`.
