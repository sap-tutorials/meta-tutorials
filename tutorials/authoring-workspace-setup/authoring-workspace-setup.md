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
requires:
  - authoring-big-picture
placeholders: auto
testedWith:
  git: "2.47+"
  vscode: "1.96+"
---

# Set Up Access, Git, and Your Tutorial Authoring Workspace
<!-- description -->Register your GitHub account with sap-tutorials, request the Tutorials Author role on SAP Business Technology Platform, explore the single-repo workspace layout, and configure Git and Visual Studio Code.

## You will learn
- How to join the `sap-tutorials` GitHub organization via the SAP Open Source Portal
- Which SAP Business Technology Platform role collection grants `/tutorials-qa/*` preview and SAGE authoring access (and how it differs from `Tutorials Admin`)
- How a single-repo `sap-tutorials/<repo>` workspace organizes `tutorials/<slug>/`, pull-request automation, and AI authoring skills
- How to configure Git, secure GitHub authentication, and a local workspace outside cloud-synced folders
- Where the hosted SAGE VS Code extension (`developers.sap.com/api-docs/sage/`) and `.claude/skills/` fit into your workflow

## Prerequisites
- Completion of :tutorial[authoring-big-picture]
- A public [GitHub.com](https://github.com) account with two-factor authentication (2FA) enabled
- Administrator rights on your workstation to install [Git](https://git-scm.com/) and [Visual Studio Code](https://code.visualstudio.com/)

---

### Join the sap-tutorials GitHub organization {time=4m}

All official developer tutorials live in public topic repositories inside the [`sap-tutorials`](https://github.com/sap-tutorials) organization on GitHub.com.

:::figure[The sap-tutorials GitHub organization on GitHub.com]{width=88% align=center}
![sap-tutorials GitHub organization overview and repositories](01-sap-tutorials-github-org.png)
:::

1. Sign in to your public **GitHub.com** account, open :menu[Settings > Emails], and verify that your SAP work email (or primary contributor email) is verified and two-factor authentication (2FA) is active.
2. If you are an SAP employee or internal contributor, open the [SAP Open Source Portal](https://portal.opensource.tools.sap/), link your public GitHub.com username, and request membership in the **`sap-tutorials`** GitHub organization.
3. Check your email or visit `https://github.com/orgs/sap-tutorials/invitation` and click :ui[Accept invitation]{type=button}.
4. Post a short note in the **Developer Tutorial Authors** channel in Microsoft Teams (or email `thomas.jung@sap.com`) naming the product topic repository you plan to contribute to so maintainers can add you to its author team.

> [!NOTE]
> External community contributors without write access are always welcome — click :ui[Fork]{type=button} on any public `sap-tutorials/<repo>` repository to open a **Markdown-only** pull request. **SAP-internal authors with write access should not use forks:** clone `sap-tutorials/<repo>` directly and work on same-repo branches (or **Git worktrees** for parallel work and parallel AI agents) so QA previews and `rules.vr` answer sync work automatically.

### Request the Tutorials Author role collection {time=3m}

While anyone can read published tutorials at `/tutorials/<slug>`, previewing pre-merge builds on `/tutorials-qa/<slug>` and connecting the SAGE authoring tools require the **`Tutorials Author`** role collection on **SAP Business Technology Platform** (`SAP BTP`).

| BTP Role Collection | Underlying Scope | Who Needs It | Surfaces Unlocked |
|---|---|---|---|
| **`Tutorials Author`** | `Tutorial.Author` | Every tutorial author and reviewer | `/tutorials-qa/<slug>` previews, SAGE authoring APIs, and hydrating `rules.vr` answers you own |
| **`Tutorials Admin`** | `Admin` | Platform operators and catalog curators only | `/admin-ui/` Fiori Elements administration shell, secret rotation, and mass catalog curation |
{.sortable .filterable}

1. Request the **`Tutorials Author`** role collection in the **Developer Tutorial Authors** Microsoft Teams channel (or reach out to `thomas.jung@sap.com` with your SAP email / IAS user ID). Regular tutorial authors do **not** need `Tutorials Admin`.
2. Once notified that **`Tutorials Author`** has been assigned, sign out of `https://developers.sap.com` completely and sign back in so the XSUAA authentication service on **Cloud Foundry runtime on SAP platform** issues a fresh token containing your new `Tutorial.Author` scope.

> [!IMPORTANT]
> Existing browser sessions cache scopes issued at sign-in time. Until you sign out and sign back in on `developers.sap.com`, `/tutorials-qa/<slug>` and SAGE will not see a newly granted **`Tutorials Author`** role collection.

> [!TROUBLESHOOT] Still receiving 403 Forbidden on `/tutorials-qa/` after signing back in?
> Open an incognito/private window, sign in to `https://developers.sap.com` with the exact corporate identity to which **`Tutorials Author`** was assigned (not a separate personal Universal ID), and retry the `/tutorials-qa/<slug>` URL. If 403 persists, share your user ID in **Developer Tutorial Authors** on Microsoft Teams.

### Explore the single-repo workspace layout {time=4m}

Every `sap-tutorials/<YOUR_TOPIC_REPO>` repository uses the **Single-Repo Authoring Workflow**, keeping your tutorial Markdown, image assets, quiz specifications, and CI workflows together in one public repository.

:::figure[Single-repo repository layout in sap-tutorials/meta-tutorials]{width=90% align=center}
![Single-repo layout showing .claude/skills, .github/workflows, tutorials, and AGENTS.md](02-meta-tutorials-repo-root.png)
:::

Open `https://github.com/sap-tutorials/<YOUR_TOPIC_REPO>` in your browser and inspect its root structure:

- **One repository for everything (`tutorials/<slug>/`):** Author `tutorials/<slug>/<slug>.md`, co-located screenshots and SVG diagrams, and `tutorials/<slug>/rules.vr` directly on a feature branch in `sap-tutorials/<YOUR_TOPIC_REPO>`.
- **Automatic QA preview & answer sync (`.github/workflows/tutorial-pr.yml`):** Opening or updating a pull request builds `/tutorials-qa/<slug>` and syncs or stages any cleartext `rules.vr` answers to SAP HANA Cloud before rewriting them to `@stored-in-ims` on your branch.
- **One-click production publish (`Squash and merge`):** Squash-merging the approved pull request into `main` publishes `/tutorials/<slug>`.
- **Built-in AI guardrails (`AGENTS.md` & `.claude/skills/`):** Pre-configured instructions and skills keep AI coding assistants aligned with `parser: v2` syntax and naming standards.

### Install Git, VS Code, and configure secure authentication {time=6m}

Set up a clean local Git and Visual Studio Code environment so file locks, line endings, and credentials never get in your way. Fill in `<YOUR_FULL_NAME>`, `<YOUR_EMAIL_ADDRESS>`, and `<YOUR_TOPIC_REPO>` in the placeholder bar above any command block to personalize every snippet automatically.

1. Install the latest [Git](https://git-scm.com/downloads) (`2.47+`) and [Visual Studio Code](https://code.visualstudio.com/).
2. Configure your global Git author identity and LF line-ending safety for your operating system:

[OPTION BEGIN [Windows]]

```console
PS> git config --global user.name "<YOUR_FULL_NAME>"
PS> git config --global user.email "<YOUR_EMAIL_ADDRESS>"
PS> git config --global core.autocrlf input
PS> git --version
git version 2.47.1.windows.1
```

[OPTION END]

[OPTION BEGIN [Mac and Linux]]

```console
$ git config --global user.name "<YOUR_FULL_NAME>"
$ git config --global user.email "<YOUR_EMAIL_ADDRESS>"
$ git config --global core.autocrlf input
$ git --version
git version 2.47.1
```

[OPTION END]

3. Authenticate securely to GitHub.com using **one** of these two approved methods:
   - **Recommended — HTTPS via Git Credential Manager / VS Code:** Click :icon[account]{label="Accounts"} in the lower-left corner of VS Code and click :ui[Sign in with GitHub]{type=button}. Git Credential Manager stores short-lived OAuth tokens in your OS keychain automatically.
   - **SSH — Ed25519 Key Protected by a Strong Passphrase:** If you prefer SSH, generate an Ed25519 key (`ssh-keygen -t ed25519 -C "<YOUR_EMAIL_ADDRESS>"`), **protect it with a strong non-empty passphrase**, add it to your OS `ssh-agent` (:icon[key]{label="SSH Key"}), and upload `id_ed25519.pub` under GitHub :menu[Settings > SSH and GPG keys]. Never create passphrase-less SSH private keys.
4. Create a local projects folder **outside** OneDrive, iCloud Drive, or Dropbox-synced directories (cloud sync daemons lock `.git/index.lock` mid-operation and corrupt working trees), then clone `sap-tutorials/<YOUR_TOPIC_REPO>` **directly** (do not fork it if you have write access):

```console
$ mkdir -p ~/projects && cd ~/projects
$ git clone https://github.com/sap-tutorials/<YOUR_TOPIC_REPO>.git
$ cd <YOUR_TOPIC_REPO>
$ code .
```

> [!TIP]
> Running multiple edits or parallel AI coding agents against the same repository? Use **Git worktrees** from this single direct clone (`git fetch origin && git worktree add --no-track ../wt-<slug>/<YOUR_TOPIC_REPO> -b feat/<slug> origin/main`, then `git push -u origin feat/<slug>`) instead of forks or extra clones. Every linked worktree pushes directly to `sap-tutorials/<YOUR_TOPIC_REPO>`, so QA previews and `rules.vr` answer sync work end-to-end.

5. Inside VS Code, press :kbd[Mod+Shift+P], type `Git: Fetch`, and press :kbd[Enter] to confirm your GitHub credentials work cleanly.

> [!RESULT]
> `Git: Fetch` completes silently with zero authentication prompts or lock errors, and the VS Code Explorer displays your repository's `tutorials/` directory.

### Preview SAGE and AI authoring skills {time=3m optional}

With Git, VS Code, and **`Tutorials Author`** ready, you can supercharge your authoring loop with **SAGE** (SAP Authoring & Grading Extension) and the built-in AI coding skills.

:::figure[The hosted SAGE VS Code extension portal at developers.sap.com/api-docs/sage/]{width=88% align=center}
![SAGE VS Code extension portal showing installation and authoring studios](03-sage-portal.png)
:::

- **SAGE Portal (`https://developers.sap.com/api-docs/sage/`):** Distributes the official `.vsix` extension for VS Code, providing live Horizon v2 preview, `/build/tags` autocomplete, screenshot annotation studios, and owner-gated hydration of `@stored-in-ims` answers in `rules.vr`. Walk through installing and connecting SAGE next in :tutorial[sage-getting-started] and :tutorial[sage-agentic-authoring-and-studios].
- **Built-in Agent Skills (`.claude/skills/` & `AGENTS.md`):** Every Single-Repo repository includes `sap-tutorial-author`, `sap-tutorial-branching`, `sap-tutorial-quiz-and-grading`, and `sap-tutorial-freshness-upgrade` so AI assistants automatically apply platform directives (`:ui`, `:menu`, `:kbd`) and approved SAP product and service naming standards (:ask[How do SAGE and .claude/skills work together when authoring a tutorial?]).

Confirm your workspace setup before moving on:

- [ ] Public GitHub.com account has 2FA enabled and is invited to `sap-tutorials`
- [ ] **`Tutorials Author`** role collection requested (and browser re-authenticated after grant)
- [ ] Target repository cloned into a non-OneDrive local folder and opened in VS Code

Next, install SAGE in :tutorial[sage-getting-started], grab the ready-to-use v2 reference file in :tutorial[authoring-starter-template], or jump straight into creating your first tutorial in :tutorial[authoring-create-tutorial].
