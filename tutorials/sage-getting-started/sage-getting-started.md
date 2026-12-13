---
author_name: Thomas Jung
author_profile: https://github.com/jung-thomas
auto_validation: true
keywords: tutorial, sage, vscode, authoring
parser: v2
primary_tag: technology-platform>sap-business-technology-platform
tags:
  - tutorial>beginner
  - tutorial>tutorial
  - technology-platform>sap-business-technology-platform
time: 25
syncGroups:
  workflow:
    label: "Repository Workflow"
    values:
      - "Single-Repo (2027 Standard)"
      - "Legacy Dual-Repo (Unmigrated)"
---

# Install and Set Up the SAGE Tutorial Authoring Extension
<!-- description --> Download the SAGE VS Code extension from developers.sap.com, configure your Single-Repo or Dual-Repo authoring workspace, and explore the Front Matter Studio, Graphical Validation Rules Studio, and side-by-side Preview.

## You will learn
- How to download and install the SAGE VS Code extension from `developers.sap.com/api-docs/sage/`
- How to run the workspace setup wizard for **Single-Repo** (`sap-tutorials/<group>`) or **Legacy Dual-Repo** (`<group>-Contribution` + `<group>`) repositories
- How author-scoped actions in SAGE (`Tutorial.Author` scope), Personal Access Tokens on `developers.sap.com/me`, and the Admin-only `/admin-ui/` shell work together
- How to use idle-debounced side-by-side **Preview**, real-time **Validation**, and the **SAP Fiori Horizon Front Matter Studio**
- How SAGE hydrates and saves `@stored-in-ims` quiz answers with SAP HANA in Single-Repo authoring and publishes via Pull Request

## Prerequisites
- [Visual Studio Code](https://code.visualstudio.com/) (Stable Build for macOS, Windows, or Linux) is installed
- You have completed :tutorial[authoring-workspace-setup] so your SAP account holds the **Tutorials Author** (`Tutorial.Author` scope) role collection and your GitHub account has access to `sap-tutorials`
- Join the [Developer Tutorial Authors Microsoft Teams Channel](https://teams.microsoft.com/l/channel/19%3A6EbgThwH454hgKLLg5CAnFG4gc9M3PCxv0Ko2zRHD8U1%40thread.tacv2/Developer%20Tutorial%20Authors?groupId=189541d0-ea24-4064-8fba-ee848177c342&tenantId=42f7676c-f455-423c-82f6-dc2d99791af7&ngc=true&allowXTenantAccess=true) for author support and announcements

---

### Download and Install the SAGE Extension {time=4m}

1. Sign in to the [SAGE Tutorial Authoring Extension portal](https://developers.sap.com/api-docs/sage/) using an SAP account assigned the **Tutorials Author** (`Tutorial.Author` scope) role collection (see :tutorial[authoring-workspace-setup] if you still need author access), and download the latest `.vsix` package.

:::figure[SAGE Tutorial Authoring Extension portal at developers.sap.com/api-docs/sage/]{width=90% align=center}
![SAGE Tutorial Authoring Extension download portal](01-sage-download-portal.png)
:::

2. Open Visual Studio Code and open the Command Palette using :menu[View > Command Palette...] (or press :kbd[Mod+Shift+P]).

3. Type `VSIX` and select :ui[Extensions: Install from VSIX...]{type=button}.

4. Select the downloaded `.vsix` file and click :ui[Install]{type=button}.

5. Select the :ui[SAGE]{type=button} owl icon in the VS Code Activity Bar on the left side of the window to open the SAGE sidebar.

> [!TIP]
> You can reopen the built-in interactive walkthrough at any time by running **Sage: Show Quick Start Guide** from the Command Palette (:kbd[Mod+Shift+P]).

### Run the Workspace Setup Wizard {time=5m}

1. In the SAGE sidebar, click :ui[Setup Workspace]{type=button} (or run **Sage: Setup Workspace** from the Command Palette).

2. **Choose Your SAGE Directory:** Click :ui[Browse]{type=button} and select the local directory where SAGE will clone your tutorial repositories (for example, `~/Documents/sap-tutorials` or `D:\projects\sap-tutorials`).

> [!NOTE]
> On corporate machines with automatic OneDrive sync on `Documents`, choosing a folder outside OneDrive (such as `C:\sap-tutorials` or `D:\projects`) keeps Git operations fast.

3. **Select Repository Groups:** Choose your workflow tab below based on whether your topic repository has migrated to the Single-Repo workflow:

[OPTION BEGIN [Single-Repo (2027 Standard)] sync=workflow]

Migrated topic areas use a **single GitHub repository** (`sap-tutorials/<group>`) carrying `.github/workflows/tutorial-pr.yml` — there is no `-Contribution` companion repository:
- Tutorial Markdown (`<slug>.md`), relative images, and `rules.vr` validation rules all live side-by-side under `tutorials/<slug>/`.
- SAGE automatically detects single-repo workspaces whenever `.github/workflows/tutorial-pr.yml` is present (or no `-Contribution` folder exists).
- Select the repository group(s) you contribute to and click :ui[Next]{type=button}.

[OPTION END]

[OPTION BEGIN [Legacy Dual-Repo (Unmigrated)] sync=workflow]

Unmigrated product areas use a **pair of GitHub repositories** in the `sap-tutorials` organization:
- A private QA repository (`<group>-Contribution`) where you author drafts, preview on `/tutorials-qa/`, and keep `rules.vr` validation rules.
- A public Production repository (`<group>`) that serves published Markdown and images on `developers.sap.com`.
- Select the repository group(s) you work with and click :ui[Next]{type=button}.

[OPTION END]

4. **Sign In to GitHub & SAP Developers Platform:**
   - Click :ui[Sign in to GitHub]{type=button} and authorize VS Code in your browser.
   - Click :ui[Sign in to SAP Developers]{type=button}. Your browser opens the SAP Fiori Horizon sign-in consent screen (`/sap-oauth/authorize`). Click :ui[Continue with SAP account]{type=button} and allow the redirect back to VS Code.

5. Click :ui[Complete Setup]{type=button}. SAGE clones your selected repositories and automatically wires the **SAP Developers MCP servers** (`.vscode/mcp.json` & `.mcp.json`) and **AI authoring skills** (`.claude/skills/`).

### Initialize Your Session and Explore the Sidebar {time=4m}

1. Click :ui[Initialize Your Sage Session]{type=button} (or run **Sage: Initialize Session**).

2. Once initialized, the SAGE sidebar displays three tree views powered directly by `AuthorSageService` / `AuthorService` using your `Tutorial.Author` scope:
   - **My Tutorials** — your assigned tutorials plus local work-in-progress tutorials, with status badges (**In Production**, **Revision-In-Progress**, **New-Unpublished**, **Just-Helping**) and inline freshness actions (`reviewTutorial`, `snoozeTutorial`).
   - **My GitHub Issues** — open GitHub issues filed against your tutorials.
   - **My Pull Requests** — active pull requests across your repositories.

3. Know where Personal Access Tokens, author tools, and admin catalog tools live:
   - **Author-scoped actions (`Tutorial.Author` scope):** `My Tutorials`, freshness review/snooze (`reviewTutorial`, `snoozeTutorial`), `rules.vr` secret hydration and saving (`hydrateRulesVr`, `saveRulesVrAnswers`), and SAP Naming Center checks all run directly inside SAGE.
   - **Personal Access Tokens (PATs):** Manage Personal Access Tokens for CLI and authenticated MCP workflows on your developer profile at [https://developers.sap.com/me](https://developers.sap.com/me).
   - **Admin Portal (`/admin-ui/`):** Clicking :ui[Admin Portal]{type=button} opens `/admin-ui/` to curate **Missions**, **Tutorial Groups**, **Reader Feedback**, and **Engagement Analytics**. Note that `/admin-ui/` requires the **Tutorials Admin** (`Admin` scope) role collection rather than regular `Tutorial.Author` access.

### Preview and Validate Your Tutorial {time=4m}

When you open any tutorial `.md` file, SAGE displays a **CodeLens action bar** at line 1:

`Preview Tutorial | QA Preview | Validate | Validation Rules (rules.vr) | Record Step (Terminal & Code) | Promote to Prod | Admin Portal`

1. Click :ui[Preview Tutorial]{type=button} (or press :kbd[Mod+Shift+V]). The preview opens **side-by-side** next to your Markdown editor so both remain visible.

2. Type changes in your Markdown editor. Notice that the preview **waits until you stop typing** for 3 seconds (`sage.previewIdleDelay`) before silently refreshing in the background — so it never interrupts your typing flow.

3. Click :ui[Validate]{type=button} in the CodeLens (or save the file with :kbd[Mod+S]). Any frontmatter, tag, directive, image, CLI deprecation, or SAP product naming issues appear in the VS Code **Problems** panel (:kbd[Mod+Shift+M]) with **1-click Quick Fixes** (:kbd[Mod+.]).

### Edit Metadata in the SAP Fiori Horizon Front Matter Studio {time=4m}

1. Right-click your tutorial in **My Tutorials** (or in the editor) and select **Sage: Edit Current File Front Matter**.

2. Use the **SAP Fiori Horizon Front Matter Studio** to configure valid `parser: v2` frontmatter keys:
   - **Core & Author:** `parser: v2`, `auto_validation: true`, `time`, `author_name`, and `author_profile`.
   - **Tags & Taxonomy:** Search the live `/build/tags` taxonomy catalog to select your `primary_tag` and `tags` (with `tutorial>beginner`, `tutorial>intermediate`, or `tutorial>advanced` first).
   - **Prerequisites & Synced Tabs:** Declare top-level prerequisite slugs in `requires: [<slug>]` (or render prerequisite cards in prose with `::requires[<slug>]`), and set `syncTabs: auto` (or custom `syncGroups`) to synchronize option tabs across steps. Glossary hover tooltips render automatically on first mention without any frontmatter key, and conditional step skip-runs use a per-step HTML comment (`<!-- skipIf: "completed:<slug>" -->`) placed right below a `###` step heading.
   - **Placeholders & Interactive Variables:** Set `placeholders: auto` to turn `<YOUR_...>` tokens into fill-in reader inputs automatically, or declare structured `variables` referenced with `` `{{var:name}}` ``.
   - **Tested With & Provenance (`testedWith`):** Click :ui[⚡ Auto-Detect Installed Versions]{type=button} to record your local `node`, `@sap/cds`, and CLI versions automatically.

3. Click :ui[Save Front Matter]{type=button} to write the updated YAML back to your tutorial file.

### Edit Quizzes in the Validation Rules Studio and Publish {time=4m}

1. Click :ui[Validation Rules (rules.vr)]{type=button} in the CodeLens at line 1 of your tutorial to open the **Graphical `rules.vr` Studio**.

2. Author single-choice quizzes, multiple-choice quizzes, AI-judged free-text questions (`###Grading: ai-judged`), `[CODECHECK_N]` code checks, `[ASSERT_N]` step assertions, or `[AUTOAUTHOR_ALL]`, then publish using your repository's workflow:

[OPTION BEGIN [Single-Repo (2027 Standard)] sync=workflow]

1. **Hydrate & Save Secret Answers via SAP HANA:**
   - When you open Validation Rules Studio in a single-repo workspace, SAGE calls `hydrateRulesVr` (`AuthorSageService` / `AuthorService`) to load your live `[x]`, `###Match`, and `###ReferenceSolution` secrets from SAP HANA into the editor.
   - When you click :ui[Save rules.vr]{type=button}, SAGE calls `saveRulesVrAnswers` to store the secret answers in SAP HANA while writing `@stored-in-ims` placeholders to `tutorials/<slug>/rules.vr` on disk so answers stay hidden on public `main`. (If you edit `rules.vr` by hand on a PR branch, mark `[x]` or write cleartext `###Match` normally — `.github/workflows/tutorial-pr.yml` syncs secrets to HANA and rewrites them to `@stored-in-ims` automatically.)

2. **Preview on QA & Publish via a Single Pull Request:**
   - Commit `tutorials/<slug>/<slug>.md`, referenced images, and `tutorials/<slug>/rules.vr` to a feature branch and open a Pull Request against `main`.
   - The `tutorial-pr.yml` workflow automatically builds your QA preview at `/tutorials-qa/<slug>` and posts the preview link on your PR.
   - Once reviewed, click :ui[Squash and Merge]{type=button} on the Pull Request to publish `/tutorials/<slug>` directly to Production.

[OPTION END]

[OPTION BEGIN [Legacy Dual-Repo (Unmigrated)] sync=workflow]

1. Click :ui[Save rules.vr]{type=button} to save `rules.vr` inside your private `<group>-Contribution` repository.

2. Right-click the tutorial in **My Tutorials** and select **Commit to QA** to push your changes to `<group>-Contribution` and verify the preview on `/tutorials-qa/<slug>`.

3. Click :ui[Promote to Prod]{type=button} in the CodeLens at line 1 to run pre-flight checks, copy `<slug>.md` and referenced assets to the public `<group>` repository (while keeping `rules.vr` in `<group>-Contribution`), and open your Production pull request.

[OPTION END]

3. Next, explore AI authoring skills, live terminal recording, and visual studios in :tutorial[sage-agentic-authoring-and-studios], or add executable step assertions and `json-render` challenges in :tutorial[use-assertions-and-challenges].
