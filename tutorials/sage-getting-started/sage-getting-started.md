---
author_name: Thomas Jung
author_profile: https://github.com/jung-thomas
auto_validation: true
keywords: tutorial, sage, vscode
parser: v2
primary_tag: technology-platform>sap-business-technology-platform
tags: [ tutorial>beginner, technology-platform>sap-business-technology-platform, tutorial>license ]
time: 25
variables:
  - name: name
    type: string
    label: Variable Name
    placeholder: my-value
---

# Install and Set Up the Sage Tutorial Authoring Extension
<!-- description --> Install the Sage VS Code extension, configure your authoring workspace with GitHub and SAP account authentication, and explore the Front Matter Studio, Graphical Validation Rules Studio, and side-by-side Preview.

## You will learn
  - How to install the Sage VS Code extension and run the workspace setup wizard
  - How to authenticate with GitHub and your SAP account (IMS)
  - How to use the **My Tutorials** view, idle-debounced side-by-side **Preview**, and real-time **Validation**
  - How to edit metadata in the **SAP Fiori Horizon Front Matter Studio** and quizzes in the **Graphical `rules.vr` Studio**
  - How to access the **Admin & Author Portal** (`/admin-ui/`) and promote tutorials from QA to Production

## Prerequisites
  - [Visual Studio Code](https://code.visualstudio.com/) (Stable Build for macOS or Windows) is installed
  - You have a personal [GitHub](https://github.com/) account registered with the [sap-tutorials OSPO organization](https://portal.opensource.tools.sap/)
  - Join the [Developer Tutorial Authors Microsoft Teams Channel](https://teams.microsoft.com/l/channel/19%3A6EbgThwH454hgKLLg5CAnFG4gc9M3PCxv0Ko2zRHD8U1%40thread.tacv2/Developer%20Tutorial%20Authors?groupId=189541d0-ea24-4064-8fba-ee848177c342&tenantId=42f7676c-f455-423c-82f6-dc2d99791af7&ngc=true&allowXTenantAccess=true) for author support and announcements

---

### Download and Install the Sage Extension {time=4m}

1. Download the latest Sage `.vsix` package from the [Sage Tutorial Extension releases page](https://github.tools.sap/developer-relations/sage-tutorial-extension/releases).

2. Open Visual Studio Code and open the Command Palette using :menu[View > Command Palette...] (or press :kbd[Mod+Shift+P]).

3. Type `VSIX` and select :ui[Extensions: Install from VSIX...]{type=button}.

4. Select the downloaded `.vsix` file and click :ui[Install]{type=button}.

5. Click the **Sage owl icon** in the VS Code Activity Bar on the left side of the window to open the Sage sidebar.

> [!TIP]
> You can also open the built-in interactive walkthrough at any time by running **Sage: Show Quick Start Guide** from the Command Palette (:kbd[Mod+Shift+P]).

### Run the Workspace Setup Wizard {time=5m}

1. In the Sage sidebar, click :ui[Setup Workspace]{type=button} (or run **Sage: Setup Workspace** from the Command Palette).

2. **Choose Your Sage Directory:** Click :ui[Browse]{type=button} and select the local directory where Sage will clone your tutorial repositories (for example, `~/Documents/sap-tutorials` or `D:\projects\sap-tutorials`).

   > [!NOTE]
   > On corporate machines with automatic OneDrive sync on `Documents`, choosing a folder outside OneDrive (such as `C:\sap-tutorials` or `D:\projects`) keeps Git operations fast.

3. **Select Repository Groups:** Each tutorial product area uses a pair of GitHub repositories in the `sap-tutorials` organization:
   - A private QA repository (`<group>-Contribution`) where you author, preview on `/tutorials-qa/`, and store `rules.vr` validation rules.
   - A public Production repository (`<group>`) that serves `developers.sap.com`.
   Select the repository group(s) you work with and click :ui[Next]{type=button}.

4. **Sign In to GitHub & SAP Account (IMS):**
   - Click :ui[Sign in to GitHub]{type=button} and authorize VS Code in your browser.
   - Click :ui[Sign in to IMS]{type=button}. Your browser opens the SAP Fiori Horizon sign-in consent screen (`/sap-oauth/authorize`). Click :ui[Continue with SAP account]{type=button} and allow the redirect back to VS Code.

5. Click :ui[Complete Setup]{type=button}. Sage forks and clones your selected repositories and automatically wires the **SAP Developers MCP servers** (`.vscode/mcp.json` & `.mcp.json`) and **AI authoring skills** (`.claude/skills/`).

### Initialize Your Session and Explore the Sidebar {time=4m}

1. Click :ui[Initialize Your Sage Session]{type=button} (or run **Sage: Initialize Session**).

2. Once initialized, the Sage sidebar displays three tree views:
   - **My Tutorials** — your assigned tutorials from IMS plus local work-in-progress tutorials, with status badges (**In Production**, **Revision-In-Progress**, **New-Unpublished**, **Just-Helping**).
   - **My GitHub Issues** — open GitHub issues filed against your tutorials.
   - **My Pull Requests** — active pull requests across your repositories.

3. Click the **$(organization) Admin Portal** icon in the **My Tutorials** header (or in the top CodeLens bar of any tutorial) to jump directly to the **SAP Tutorials Admin & Author Portal** (`/admin-ui/`) to manage **Missions**, **Tutorial Groups**, **Reader Feedback**, **Engagement Analytics**, or **Personal Access Tokens**.

### Preview and Validate Your Tutorial {time=4m}

When you open any tutorial `.md` file, Sage displays a **CodeLens action bar** at line 1:

`Preview Tutorial | QA Preview | Validate | Validation Rules (rules.vr) | Record Step (Terminal & Code) | Promote to Prod | Admin Portal`

1. Click :ui[Preview Tutorial]{type=button} (or press :kbd[Mod+Shift+V]). The preview opens **side-by-side** next to your Markdown editor so both remain visible.

2. Type changes in your Markdown editor. Notice that the preview **waits until you stop typing** for 3 seconds (`sage.previewIdleDelay`) before silently refreshing in the background — so it never interrupts your typing flow.

3. Click :ui[Validate]{type=button} in the CodeLens (or save the file with :kbd[Mod+S]). Any frontmatter, tag, directive, image, CLI deprecation, or SAP product naming issues appear in the VS Code **Problems** panel (:kbd[Mod+Shift+M]) with **1-click Quick Fixes** (:kbd[Mod+.]).

### Edit Metadata in the SAP Fiori Horizon Front Matter Studio {time=4m}

1. Right-click your tutorial in **My Tutorials** (or in the editor) and select **Sage: Edit Current File Front Matter**.

2. Use the **SAP Fiori Horizon Front Matter Studio** to configure:
   - **Core & Author:** `parser: v2`, `auto_validation: true`, `time`, `author_name`, and `author_profile`.
   - **Tags & Taxonomy:** Search the live IMS tag catalog to select your `primary_tag` and experience level (`tutorial>beginner`, `tutorial>intermediate`, or `tutorial>advanced`).
   - **Branching & Skip-Run:** Configure `syncTabs: auto`, `glossary: auto`, and `skipIf.hasCompleted`.
   - **Interactive Variables (`{{var:name}}`):** Add user-customizable placeholders for code blocks and prose.
   - **Tested With & Provenance (`testedWith`):** Click :ui[⚡ Auto-Detect Installed Versions]{type=button} to record your local `Node.js`, `@sap/cds-dk`, and `cf CLI` versions automatically.

3. Click :ui[Save Front Matter]{type=button} to write the updated YAML back to your tutorial file.

### Edit Quizzes in the Graphical Validation Rules Studio and Promote to Production {time=4m}

1. Click :ui[Validation Rules (rules.vr)]{type=button} in the CodeLens at line 1 of your tutorial.

2. Use the **Graphical `rules.vr` Studio** to add single-choice quizzes, multiple-choice quizzes, AI-judged free-text questions (`###Grading: ai-judged`), `[CODECHECK_N]` code checks, `[ASSERT_N]` step verification rules, or `[AUTOAUTHOR_ALL]`, then click :ui[Save rules.vr]{type=button}.

3. When your tutorial is ready to publish:
   - Right-click the tutorial in **My Tutorials** and select **Commit to QA** to push your changes to `<repo>-Contribution` and verify on `/tutorials-qa/<slug>`.
   - Click :ui[Promote to Prod]{type=button} in the CodeLens at line 1 to run pre-flight checks, copy `<slug>.md` and referenced assets to the public Production repository (while keeping `rules.vr` in `-Contribution`), and open your Production pull request.
   - For the next step in mastering Sage's AI and visual studios, continue with :tutorial[sage-agentic-authoring-and-studios].

