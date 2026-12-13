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
---

# Create and Structure a New Tutorial
<!-- description -->Choose a globally unique slug, scaffold the single-repo folder layout, write validated YAML frontmatter and semantic v2 steps, and attach a starter quiz in rules.vr.

## You will learn
- How to pick a globally unique, lowercase slug (`[a-z0-9-]`) and write an imperative, verb-led title using current SAP product names
- How to organize `tutorials/<slug>/<slug>.md`, co-located screenshots, and `rules.vr` inside a single-repo workspace
- How to write `parser: v2` YAML frontmatter and verify taxonomy tags with SAGE Tag IntelliSense or the live `/build/tags` endpoint
- How to structure the introduction, timed `###` steps, semantic UI directives (`:ui`, `:menu`, `:kbd`, `:icon`), interactive checklists, and a starter `rules.vr` quiz

## Prerequisites
- Completed [Understand the SAP Developer Tutorials Platform](authoring-big-picture) and [Set Up Your Authoring Workspace](authoring-workspace-setup)
- A GitHub account with access to a topic repository in the [sap-tutorials](https://github.com/sap-tutorials) organization
- Visual Studio Code with the [SAP Authoring & Governance Extension (SAGE)](https://developers.sap.com/api-docs/sage/) installed (see [Get Started with SAGE](sage-getting-started))

---

### Choose a slug and create the tutorial folder {time=4m}

Every tutorial on `developers.sap.com` is addressed by a canonical **slug** that determines its folder name, Markdown filename, and public URL (`https://developers.sap.com/tutorials/<slug>`).

1. Design a slug and title that follow the platform naming rules:

   | Element | Requirement | Good example | Avoid |
   | --- | --- | --- | --- |
   | **Slug** | Lowercase letters, digits, and hyphens only (`[a-z0-9-]`), under 50 characters, globally unique across all `sap-tutorials` repos | `cap-hana-cloud-service` | `CAP_HANA_Tutorial_v2` |
   | **Public URL** | Extensionless path `/tutorials/<slug>` | `/tutorials/cap-hana-cloud-service` | Adding file extensions or query suffixes |
   | **Title (`# H1`)** | Imperative, verb-led, using approved SAP product names at first mention | `Deploy a CAP Service to Cloud Foundry Runtime on SAP Platform` | `Overview of BTP CF Deployment` |
   {.sortable .filterable}

2. Check that your chosen slug is available and scaffold the folder on a feature branch (never on `main`):

   - **In Visual Studio Code with SAGE:** Press :kbd[Mod+Shift+P] to open :menu[View > Command Palette], run :ui[SAGE: Create New Tutorial]{type=button}, and enter your slug. SAGE queries `AuthorSageService.isSlugAvailable` automatically before generating the files.
   - **From the command line or starter scaffold:** Copy the structure from :tutorial[authoring-starter-template] into `tutorials/<slug>/` on a new Git branch.

   ```console
   $ git switch main && git pull --ff-only
   $ git switch -c feat/cap-hana-cloud-service
   $ mkdir -p tutorials/cap-hana-cloud-service
   ```

3. Keep every file belonging to the tutorial inside `tutorials/<slug>/`:

   ```tree
   tutorials/
     cap-hana-cloud-service/
       + cap-hana-cloud-service.md          # Tutorial Markdown (basename matches folder)
       + rules.vr                           # Quiz & validation rules (co-located in single-repo)
       + 01-project-structure.png           # Numbered, slug-scoped relative screenshots
       + 02-service-preview.png             # Referenced as ![alt](02-service-preview.png)
   ```

   :::figure[Single-repo tutorial folder layout on GitHub showing the Markdown source and rules.vr side by side]{width=85% align=center}
   ![GitHub folder view of tutorials/<slug>/ containing <slug>.md and rules.vr](01-tutorial-slug-folder.png)
   :::

> [!TIP]
> Always reference images with **relative filenames** such as `![Service preview](02-service-preview.png)`. Never paste raw `https://github.com/...` image URLs — the build pipeline rewrites relative paths to optimized CDN assets automatically for both `/tutorials-qa/<slug>` and `/tutorials/<slug>`.

### Author YAML frontmatter and verify taxonomy tags {time=5m}

Open `tutorials/<slug>/<slug>.md` and start the file on line 1 with a `parser: v2` YAML frontmatter block. Click each numbered note below to inspect how every field works:

:::walkthrough
```yaml
---
parser: v2
auto_validation: true
primary_tag: sap-cloud-application-programming-model
tags:
  - tutorial>beginner
  - sap-cloud-application-programming-model
  - technology-platform>sap-business-technology-platform
time: 20
author_name: Thomas Jung
author_profile: https://github.com/jung-thomas
testedWith:
  "@sap/cds": "10.x"
  node: "22"
placeholders: auto
---
```

1. {1-2} Open the YAML frontmatter on line 1 and declare `parser: v2` (required for every tutorial).
2. {3} Set `auto_validation: true` whenever `tutorials/<slug>/rules.vr` is present; omit or set `false` only if the tutorial has no quiz.
3. {4-8} Choose `primary_tag` and `tags` from the live tag catalog. The first entry in `tags` must be `tutorial>beginner`, `tutorial>intermediate`, or `tutorial>advanced`.
4. {9-11} Set `time` as an integer number of minutes (never `"20 min"`) and always pair `author_name` with your GitHub `author_profile` URL so your avatar and byline render properly.
5. {12-16} Declare verified tool versions in `testedWith` (powers the Horizon version badge and freshness detector), opt into `placeholders: auto` for interactive `<YOUR_...>` tokens, and close with `---`.
:::

1. Verify `primary_tag` and every entry in `tags` before committing:

   - **In SAGE:** Place your cursor inside `primary_tag:` or `tags:` and press :kbd[Mod+Space] to trigger **Tag IntelliSense** backed by the live catalog.
   - **From a terminal:** Query the live production `/build/tags` endpoint directly with `curl` and `jq`:

   ```console
   $ curl -fsSL https://tutorial-system-prod-tutorials-srv.cfapps.eu10-005.hana.ondemand.com/build/tags | jq '.tags[] | select(contains("cloud-application-programming"))'
   "sap-cloud-application-programming-model"
   ```

> [!WARNING]
> Stick strictly to supported `parser: v2` frontmatter keys (`parser`, `auto_validation`, `primary_tag`, `tags`, `time`, `author_name`, `author_profile`, `testedWith`, `variables`, `placeholders`, `syncTabs`, `syncGroups`, `osOverrides`, `video`). Do not invent undocumented keys, and never leave `author_profile` blank when `author_name` is set.

Unsure which tags or runtime options fit your scenario? :ask[Which frontmatter fields are required in a parser v2 SAP tutorial?]

### Write the introduction and semantic steps {time=5m}

Immediately below the closing `---` of your frontmatter, add the tutorial introduction followed by `---` and your `###` steps.

1. Structure the introduction with four exact elements in order:
   - A single `# Title` (`H1`) heading.
   - `<!-- description -->` on the **very next line**, followed by a crisp 1–2 sentence summary displayed on search cards and social previews.
   - `## You will learn` containing a bullet list of concrete learner outcomes.
   - `## Prerequisites` containing a **contiguous bullet list only** (no loose prose paragraphs or callouts inside `## Prerequisites`), closed by a horizontal rule (`---`).

2. Inside any step body, you can also embed rich prerequisite cards with `::requires[slug]` (or `{optional}`) so signed-in learners see live completion badges and time estimates:

::requires[authoring-workspace-setup]{optional}

3. Write each step as an `###` (`H3`) heading with `{time=Xm}` (or `{time=2m optional}` for bonus exploration steps — at least one step in every tutorial must remain required):

   ```markdown
   # Deploy a CAP Service to Cloud Foundry Runtime on SAP Platform
   <!-- description -->Scaffold, test, and deploy a Node.js CAP service to Cloud Foundry runtime on SAP platform.

   ## You will learn
   - How to scaffold a CAP service with `@sap/cds-dk`
   - How to verify OData V4 endpoints locally with `cds watch`

   ## Prerequisites
   - Node.js 22 LTS installed locally
   - Completed [Set Up Your Authoring Workspace](authoring-workspace-setup)

   ---

   ### Scaffold and run the service {time=5m}

   1. Open :menu[Terminal > New Terminal] in Visual Studio Code and start the local server.
   2. Press :kbd[Mod+S] after editing `srv/cat-service.cds`, then click :ui[Open in New Tab]{type=button}.
   3. Confirm the status indicator shows :icon[accept]{label="Ready"} and check off your setup:
      - [ ] `cds watch` serves `http://localhost:4004`
      - [ ] Metadata document loads cleanly
   ```

4. Follow three formatting habits that prevent the most common author lint issues:
   - **Keep numbered list items flush:** Align `1.`, `2.`, and `3.` at column 0 (never indent `2.` under `1.`, which nests a sub-list and resets step numbering).
   - **Use semantic directives instead of bold UI prose:** Prefer `:ui[Save]{type=button}`, `:menu[File > New]`, `:kbd[Mod+Shift+P]`, and `:icon[add]{label="Add"}` (explored in depth in :tutorial[directive-ui-instructions] and :tutorial[directive-code-blocks]).
   - **Use interactive variables and checklists:** Standard `- [ ]` task items persist learner progress across reloads, and `placeholders: auto` turns `<YOUR_SUBACCOUNT>` tokens into an interactive **Your values** bar at the top of the page.

   :::figure[Rendered Horizon tutorial showing the introduction, interactive variables bar, and navigable steps]{width=90% align=center}
   ![Rendered Horizon tutorial page with variables bar and step navigation](02-tutorial-variables-and-steps.png)
   :::

### Add a starter quiz in rules.vr {time=4m}

Quizzes verify comprehension and award completion credit on `developers.sap.com`. In single-repo repositories (`#1729`), `tutorials/<slug>/rules.vr` lives right next to `<slug>.md` — and for brand-new tutorials (`#3420`), you ship both `<slug>.md` and `rules.vr` **together in a single pull request**.

1. Confirm `auto_validation: true` is set in `<slug>.md` frontmatter.
2. Create `tutorials/<slug>/rules.vr` with `[VALIDATE_N]` blocks, where `N` is the exact **1-based `###` step number** in `<slug>.md`:

   ```text
   [VALIDATE_1]
   ###Rule
   single-choice

   ###Question
   Which command starts the local CAP development server with live reload?

   ###Match
   [ ] cds build --production
   [x] cds watch
   [ ] npm init
   [VALIDATE_1]
   ```

3. Mark the real answer with `[x]` (for `single-choice` or `multiple-choice`) or write the cleartext answer under `###Match` (for `exact-match`, `alpha-only`, or `ai-judged`).

> [!IMPORTANT]
> You write real `[x]` or `###Match` answers on your pull request branch, **never** `@stored-in-ims` by hand for a new question. When you open your PR, `.github/workflows/tutorial-pr.yml` stages the secret answers in HANA (`StagedRulesVrAnswers`, `#3420`) so deterministic quizzes work immediately on `/tutorials-qa/<slug>`, and commits back a sanitized `rules.vr` (`[ ]` + `@stored-in-ims`) before merge. For AI-graded free-text, `[AUTOAUTHOR_*]`, `[CODECHECK_N]`, and `[ASSERT_N]`, see :tutorial[authoring-validation-rules] and :tutorial[sage-agentic-authoring-and-studios].

### Preview locally in SAGE and run a pre-PR check {time=2m optional}

Before opening your pull request, render your tutorial locally in Visual Studio Code with SAGE to verify step pacing, directives, images, and quiz interactions.

1. Open `tutorials/<slug>/<slug>.md` in Visual Studio Code.
2. Press :kbd[Mod+Shift+V] (or click :icon[inspection]{label="Preview"} in the editor title bar and select :ui[SAGE: Open Tutorial Preview]{type=button}) to launch the side-by-side Horizon preview.
3. Walk through this pre-PR checklist right here:
   - [ ] Folder and Markdown file match `tutorials/<slug>/<slug>.md` in lowercase `[a-z0-9-]`
   - [ ] `primary_tag` and `tags` exist in `/build/tags`, with `tutorial>beginner`, `tutorial>intermediate`, or `tutorial>advanced` first
   - [ ] `# Title` is followed immediately by `<!-- description -->`, `## You will learn`, `## Prerequisites` (contiguous bullets only), and `---`
   - [ ] Every image uses a relative path inside `tutorials/<slug>/` and renders in SAGE preview
   - [ ] Every `[VALIDATE_N]` block in `rules.vr` matches its 1-based `###` step number and `auto_validation: true` is set

> [!RESULT]
> Your new tutorial and `rules.vr` quiz render cleanly in Horizon preview with zero broken images or unknown directives. Next, continue to :tutorial[authoring-publish-tutorial] in :mission[tutorial-authoring] to open your pull request, inspect `/tutorials-qa/<slug>`, and publish to production. If you have questions along the way, reach out in the **Developer Tutorial Authors** Microsoft Teams channel or contact `thomas.jung@sap.com`.
