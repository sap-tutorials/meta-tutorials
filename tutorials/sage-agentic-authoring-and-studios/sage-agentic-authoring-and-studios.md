---
author_name: Thomas Jung
author_profile: https://github.com/jung-thomas
auto_validation: true
keywords: tutorial, sage, ai, mcp, authoring
parser: v2
primary_tag: technology-platform>sap-business-technology-platform
tags:
  - tutorial>intermediate
  - tutorial>tutorial
  - technology-platform>sap-business-technology-platform
  - artificial-intelligence
time: 30
syncGroups:
  workflow:
    label: "Repository Workflow"
    values:
      - "Single-Repo (2027 Standard)"
      - "Legacy Dual-Repo (Unmigrated)"
variables:
  - name: name
    type: string
    label: Variable Name
    placeholder: my-value
  - name: subaccount_id
    type: string
    label: Subaccount ID
    placeholder: my-trial-subaccount
---

# Author, Record, and Validate Tutorials with SAGE's AI & Visual Studios
<!-- description --> Use SAGE's AI skills, MCP servers, SAP Naming Center tools, Live Step Recorder, Visual Screenshot Hotspot Studio, Graphical Validation Rules Studio, and v2 Directive IntelliSense to author and maintain SAP Developer Tutorials.

## You will learn
- How to sync the **SAP Developers MCP servers** and **AI authoring skills** across Single-Repo or Dual-Repo workspaces and use all six `#sage_*` VS Code Language Model tools
- How to configure `syncTabs: auto`, `placeholders: auto`, `requires`, `variables` (`{{var:name}}`), per-step `skipIf` comments, and `testedWith` provenance in the **SAP Fiori Horizon Front Matter Studio**
- How to use **Live v2 Directive & Tag IntelliSense** (:kbd[Ctrl+Space]) and **1-Click Quick Fixes** (:kbd[Mod+.]) for SAP Naming Center rules and CLI deprecations
- How to record terminal commands and code changes into a complete step (with `.cast` recordings, `tree` blocks, `[!code ++]` diffs, and `[ASSERT_N]`) using the **Live Step Recorder**
- How to paste clipboard screenshots (:kbd[Mod+Alt+V]) and place interactive callout pins in the **Visual Screenshot Hotspot Studio**
- How to author `@stored-in-ims` quizzes, `[GRADING_CONTEXT]`, `[CODECHECK_N]`, `[ASSERT_N]`, and `[CHALLENGE_*]` widgets in the **Graphical `rules.vr` Studio** and publish to Production

## Prerequisites
- You have installed and configured the SAGE extension (:tutorial[sage-getting-started])
- You have cloned a migrated Single-Repo (`sap-tutorials/<group>`) — or a `<group>-Contribution` and `<group>` repository pair for unmigrated topics — in your SAGE workspace

---

### Sync AI Authoring Skills, MCP Servers, and VS Code LM Tools {time=4m}

SAGE automatically configures your workspace so AI coding assistants (GitHub Copilot Chat, Claude Code, OpenCode, and Cursor) understand all `developers.sap.com` v2 parser conventions and can query the live SAP Tutorials platform.

1. Open the Command Palette (:kbd[Mod+Shift+P]) and run **Sage: Sync AI Authoring Skills & MCP**.

2. SAGE provisions:
   - **`.vscode/mcp.json` and `.mcp.json`** with the four SAP Developers MCP endpoints (`sap-developers-search`, `sap-developers-graph`, `sap-developers-homepage`, and `sap-developers-auth`).
   - **`.claude/skills/`** tailored to your repository workflow:
     - In **Single-Repo** workspaces (`sap-tutorials/<group>`), SAGE syncs the **4 single-repo authoring skills** (`sap-tutorial-author`, `sap-tutorial-branching`, `sap-tutorial-freshness-upgrade`, and `sap-tutorial-quiz-and-grading`) plus the single-repo `AGENTS.md`, `CLAUDE.md`, and `.github/copilot-instructions.md`.
     - In unmigrated **Dual-Repo** workspaces (`<group>-Contribution`), SAGE additionally syncs `tutorial-qa-to-prod` for dual-repo QA-to-Prod promotion.

3. In GitHub Copilot Chat, reference any of the six native **SAGE Language Model Tools**:
   - `#sage_validate_tutorial` — runs the full v2 Markdown validator and `rules.vr` validator on a file
   - `#sage_lookup_sap_naming` — queries the live SAP Naming Center integration for official product terminology, approved names, and branding guidance
   - `#sage_check_product_naming` — audits tutorial prose against all 27 approved Tranche 1 & 2 SAP product naming rules
   - `#sage_search_tags` — searches the official `/build/tags` taxonomy catalog
   - `#sage_check_slug_available` — checks whether a candidate tutorial slug is globally available
   - `#sage_generate_verify_script` — compiles `[ASSERT_N]` blocks from `rules.vr` into a runnable `verify.sh` script

### Configure Modern v2 Front Matter & Auto-Detect Provenance Versions {time=4m}

1. Open a tutorial `.md` file and run **Sage: Edit Current File Front Matter** from the Command Palette or sidebar context menu.

2. In the **SAP Fiori Horizon Front Matter Studio**, explore the five sections:
   - **Core & Author:** Set `parser: v2`, `auto_validation: true`, `time`, `author_name`, and `author_profile`.
   - **Tags & Taxonomy:** Search and select your `primary_tag` and secondary `tags` (with `tutorial>beginner`, `tutorial>intermediate`, or `tutorial>advanced` first).
   - **Prerequisites, Synced Tabs & Step Skip-Runs:**
     - Set `syncTabs: auto` (or declare custom `syncGroups`) to synchronize `[OPTION BEGIN [...]]` tabs (`Node.js`/`Java`, `HANA`/`PostgreSQL`, `Trial`/`Enterprise`, `VS Code`/`BAS`) across all steps.
     - Set `placeholders: auto` to detect `<YOUR_...>` and `<MY_...>` tokens automatically as interactive reader inputs.
     - Add top-level prerequisite tutorial slugs in `requires: [<slug>]` (or `::requires[<slug>]` in prose). Note that SAP glossary tooltips render automatically on first mention without any frontmatter key, and conditional step skip-runs are authored per step as an HTML comment (`<!-- skipIf: "completed:<slug>" -->`) right below a `###` step heading.
   - **Interactive Variables (`{{var:name}}`):** Click :ui[+ Add Variable]{type=button} to define user inputs (such as `subaccount_id`) that live-substitute `{{var:subaccount_id}}` in code blocks and prose.
   - **Tested With & Provenance (`testedWith`):** Click :ui[⚡ Auto-Detect Installed Versions]{type=button} to automatically populate your local `node`, `@sap/cds`, and CLI versions.

3. Click :ui[Save Front Matter]{type=button}.

### Use Live v2 IntelliSense, Tag Autocomplete & 1-Click Quick Fixes {time=4m}

SAGE provides real-time IntelliSense (:kbd[Ctrl+Space]) and Quick Fixes (:kbd[Mod+.]) directly in the Markdown editor:

1. **Frontmatter Tag IntelliSense:** Place your cursor on `primary_tag:` or inside `tags: [ ... ]` in the YAML frontmatter and press :kbd[Ctrl+Space]. Type a product or topic name (such as `business-technology-platform` or `artificial-intelligence`) to autocomplete the canonical tag.

2. **Directive, Callout, Smart-Link & Variable IntelliSense:** Inside any step, type:
   - `:` to autocomplete `:ui[Label]{type=button}`, `:menu[File > Save]`, `:kbd[Mod+S]`, `:icon[accept]`, `:ask[Prompt]`, `::compare`, `::diagram`, `::cast`, `:::walkthrough`, or `:::figure`.
   - `> [!` to autocomplete `[!NOTE]`, `[!TIP]`, `[!WARNING]`, `[!IMPORTANT]`, `[!CAUTION]`, `[!RESULT]`, `[!HINT]`, `[!SOLUTION]`, `[!TROUBLESHOOT]`, or `[!DETAILS] Title`.
   - `:tutorial[` or `::requires[` to autocomplete tutorial slugs with their titles.
   - `{{var:` to autocomplete variable names declared in your frontmatter `variables:` list.

3. **1-Click Quick Fixes (:kbd[Mod+.]):**
   - Hover over any outdated SAP product name (Tranches 1 & 2, such as `PostgreSQL on SAP BTP` or `SAP BTP, Cloud Foundry runtime`) and press :kbd[Mod+.] to replace it with the approved first-mention or short-form name.
   - Hover over deprecated CLI commands in shell fences (such as `cds serve --in-memory` or `cf push -n`) and press :kbd[Mod+.] to rewrite them.
   - Place your cursor on a line containing `click **Deploy**` or `` `Ctrl+Shift+P` `` and press :kbd[Mod+.] to convert them into `:ui[Deploy]{type=button}` and `:kbd[Mod+Shift+P]`.

4. **Per-Step Duration CodeLenses:** Above every `### Step N` heading, click :ui[$(clock) Step N: Stamp {time=Xm}]{type=button} to stamp the estimated step duration and update the total `time:` in frontmatter.

### Insert Architecture Diagrams (`::diagram`) & Code Walkthroughs (`:::walkthrough`) {time=3m}

1. Right-click in your tutorial editor and select **Sage: Insert Architecture / Sequence Diagram (`::diagram`)**.

2. Pick from five ready-to-customize SAP diagram templates:
   - *SAP CAP + SAP HANA Cloud + AppRouter Architecture*
   - *OAuth 2.0 Authorization Code + PKCE Sequence Diagram*
   - *SAP AI Core & HANA Vector Engine RAG Pipeline*
   - *Event-Driven Integration (SAP S/4HANA -> Event Mesh -> CAP)*
   - *Multi-Target Application (MTA) Build & Cloud Foundry Deploy*

3. To create an interactive multi-stage code walkthrough, select one or more code blocks, right-click, and select **Sage: Insert / Wrap Multi-Stage Code Walkthrough (`:::walkthrough`)**.

### Record Terminal Commands & Code Changes with the Live Step Recorder {time=5m}

Instead of copying and pasting terminal outputs and diffs by hand, record your step live:

1. Click :ui[$(record) Record Step (Terminal & Code)]{type=button} in the CodeLens at line 1 (or **Sage: Record Step** in the bottom status bar). The status bar turns orange: `$(record) Sage Recording Step (0 cmd, 0 file) — Click to Finish`.

2. Open a VS Code integrated terminal (:menu[Terminal > New Terminal]) and run your tutorial commands (for example, `cds init` or `node -v`), then create or edit your project files and save them.

3. Click :ui[$(debug-stop) Stop Step Recording & Synthesize Step]{type=button} in the CodeLens (or click the orange status bar button):
   - Enter a step title (for example, `Initialize the CAP Project`).
   - Choose **Insert at cursor** (or **Append to end of tutorial**).
   - Choose **Yes** to save an asciinema v2 `.cast` terminal recording (`::cast[...]`) and **Yes** to append `[ASSERT_N]` verification specs to `rules.vr`.

> [!RESULT]
> SAGE inserts a complete `### Initialize the CAP Project {time=Xm}` step containing the `::cast[...]` player, sanitized ```` ```console ```` blocks, `> [!RESULT]` callouts, ASCII ```` ```tree ```` blocks for created files, and `[!code ++]` / `[!code --]` diffs for modified files!

### Paste Clipboard Screenshots & Annotate Callouts in the Visual Hotspot Studio {time=4m}

1. Capture a screenshot to your system clipboard (for example, using :kbd[Win+Shift+S] on Windows or :kbd[Meta+Ctrl+Shift+4] on macOS).

2. Place your cursor inside a tutorial step and press :kbd[Mod+Alt+V] (or right-click and select **Paste Clipboard Screenshot into Tutorial Step**).
   - SAGE automatically suggests a step-prefixed filename such as `01-initialize-the-cap-project.png`, saves the PNG into your tutorial directory, and inserts `![Alt Text](01-initialize-the-cap-project.png)`.

3. Click :ui[$(target) Annotate Hotspots Visually]{type=button} in the CodeLens right above the image line (or in the notification toast):
   - Click anywhere on the screenshot in the **Visual Hotspot Studio** canvas to place numbered pins (`1`, `2`, `3`).
   - Drag pins to adjust their coordinates, optionally attach a Playwright UI-drift recapture recipe (`.screenshots.json`), and type the explanation for each pin in the right-hand panel.
   - Click :ui[Apply Hotspots & Save Recipe]{type=button}. SAGE updates the image line with `{hotspots="1:x%,y% 2:x%,y%"}` followed immediately by the synchronized numbered list. When UI themes change, run **Sage: Re-capture Tutorial Screenshots & Recalculate Hotspots (Playwright)** to re-snap the PNGs and recalculate hotspot coordinates automatically.

### Build Quizzes, AI Grading, `json-render` Challenges & Assertions {time=4m}

1. Click :ui[$(tasklist) Validation Rules (rules.vr)]{type=button} in the CodeLens at line 1 (or click :ui[$(tasklist) + Step N Quiz / Rule]{type=button} above any step heading).
   - In **Single-Repo** workspaces, SAGE automatically calls `hydrateRulesVr` (`AuthorSageService` / `AuthorService`) on open so your stored `[x]`, `###Match`, and `###ReferenceSolution` secrets from SAP HANA appear live in the visual studio.

2. In the **SAP Fiori Horizon Validation Rules Studio**:
   - **Global AI & Challenge Directives:** Toggle `[AUTOAUTHOR_ALL]`, `[AUTOAUTHOR_ALL:mcq]`, `[AUTOAUTHOR_VIDEO_ALL url=...]`, `[GRADING_CONTEXT]` (`###Domain`, `###GradingCriteria`, `###CommonMistakes`), or opt in to interactive `json-render` Challenge Widgets globally via `[CHALLENGE_CAPSTONE]` (recommended) or `[CHALLENGE_ALL]`.
   - **Add Per-Step Rules:** Use the **+ Add Step Rule** toolbar to add:
     - **+ Single-Choice Quiz** or **+ Multiple-Choice Quiz** (click radio buttons or checkboxes to mark `[x]` correct options visually)
     - **+ AI-Judged Free-Text** (`###Rule: exact-match` + `###Grading: ai-judged`)
     - **+ AI CodeCheck (`[CODECHECK_N]`)** (`###Goal`, `###Language`, `###Hints`, `###ReferenceSolution`)
     - **+ Step Assertion (`[ASSERT_N]`)** (`cmd`, `http`, or `file` verification checks) and per-step `[CHALLENGE_N]` (`:mcq` / `:text`) opt-ins (see :tutorial[use-assertions-and-challenges] for a complete deep dive)
   - Click :ui[▶ Test Assertions (verify.sh)]{type=button} in the header bar to preview or run the compiled `verify.sh` script against your workspace.
   - Click :ui[Save rules.vr]{type=button}. In Single-Repo workspaces, SAGE calls `saveRulesVrAnswers` to persist secret answers directly to SAP HANA while writing `@stored-in-ims` to `tutorials/<slug>/rules.vr` on disk and ensuring `auto_validation: true` is set in frontmatter.

3. To visually compose a custom guardrailed generative-UI step challenge (`json-render`), click :ui[$(extensions) + Challenge Widget]{type=button} above any step heading and arrange `heading`, `prose`, 4-option `mcq`, and AI-graded `freeText` nodes with live preview and server-side anti-leak answer separation.

### Use the Learner Friction Heatmap, KG Radar, Video Converter & Snippet Library {time=4m}

1. **In-Editor Learner Friction Heatmap:** Click :ui[$(flame) Learner Heatmap]{type=button} at line 1 to load live step completion rates, quiz retry rates, and step-mapped learner feedback comments. Click any step's friction badge (`🔥 Drop-off ~X% · Retry Y%`) to insert a pre-filled `> [!TROUBLESHOOT]` callout.

2. **Knowledge Graph Prerequisite & Gap Radar:** Click :ui[$(compass) KG Radar]{type=button} at line 1 to detect implicit prerequisites from your CLI commands (`cf`, `cds`, `btp`, HANA Cloud, ABAP ADT), add `requires: [<slug>]` or a per-step `<!-- skipIf: "completed:<slug>" -->` comment in one click, and view recommended Missions and Groups.

3. **YouTube / SAP TechEd Video-to-Tutorial Converter:** Run **Sage: Generate Tutorial from YouTube Video or SAP TechEd Session** from the Command Palette (:kbd[Mod+Shift+P]) to scaffold a complete `parser: v2` tutorial and `[AUTOAUTHOR_VIDEO_ALL]` rules from any YouTube video URL or live SAP TechEd session.

4. **Reusable Snippet (`::include`) Browser & Extractor:** Highlight any repeatable setup instructions, right-click, and select **Extract Selection to Shared Snippet (`_snippets/`)** (or run **Sage: Browse & Insert Reusable Snippet (`::include`)**).

### Publish to Production & Manage Personal Access Tokens and Catalog Items {time=2m}

1. **Check Links & Branching Consistency:** Right-click in the editor and run **Sage: Check External Links & `:tutorial[slug]` References**, **Sage: Audit Option Tabs & Branching Consistency**, and **Sage: Audit & Clean Orphaned / Case-Mismatched Tutorial Images**.

2. **Preview on QA & Publish to Production:**

[OPTION BEGIN [Single-Repo (2027 Standard)] sync=workflow]

Push your feature branch (`tutorials/<slug>/<slug>.md`, images, and `@stored-in-ims` `rules.vr`) and open a Pull Request against `main`:
- `.github/workflows/tutorial-pr.yml` builds your QA preview at `/tutorials-qa/<slug>` (stripping any `%%` author notes and `:::qa-only` blocks automatically on Production) and posts the preview URL on your PR.
- Once verified, click :ui[Squash and Merge]{type=button} on GitHub to publish `/tutorials/<slug>` to Production.

[OPTION END]

[OPTION BEGIN [Legacy Dual-Repo (Unmigrated)] sync=workflow]

Click :ui[$(rocket) Promote to Prod]{type=button} in the CodeLens at line 1:
- SAGE verifies there are no validation errors or missing assets, offers to strip any `%%` author notes or `:::qa-only` blocks, copies `<slug>.md` and referenced assets from `<group>-Contribution` to the public `<group>` Production repository (keeping `rules.vr` in `-Contribution`), and opens your Production pull request.

[OPTION END]

3. **Manage Personal Access Tokens & Catalog Items:**
   - **Personal Access Tokens (`Tutorial.Author` or any signed-in developer):** Create, inspect, or revoke Personal Access Tokens at [https://developers.sap.com/me](https://developers.sap.com/me). Author-scoped operations (`My Tutorials`, `reviewTutorial`, `snoozeTutorial`, `hydrateRulesVr`, `saveRulesVrAnswers`, Naming Center checks) run directly inside SAGE without opening `/admin-ui/`.
   - **Admin Catalog & Analytics Shell (`Tutorials Admin` role required):** If your account holds the **Tutorials Admin** (`Admin` scope) role collection, click :ui[$(organization) Admin Portal]{type=button} at line 1 to open `/admin-ui/#missions`, `/admin-ui/#groups`, `/admin-ui/#feedbackList`, or `/admin-ui/#tutorialEngagement`.
