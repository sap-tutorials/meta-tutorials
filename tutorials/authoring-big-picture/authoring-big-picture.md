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

# Understand the SAP Developers Tutorial Platform
<!-- description -->Explore how hands-on tutorials, groups, and missions fit into the SAP Developer Center, how single-repo publishing works on SAP HANA Cloud, and how one Markdown source serves both human learners and AI coding agents.

## You will learn
- How outcome-driven tutorials complement SAP Help Portal documentation and `SAP-samples` reference code
- How **Tutorials**, **Groups**, and **Missions** organize learning paths, completion rollups, badges, and App Space events
- How the **Single-Repo Authoring Workflow** builds QA previews and production pages backed by SAP HANA Cloud and CAP
- How every tutorial serves both human developers in the Horizon UI and AI coding agents via `.md`, `/skill`, `/llms.txt`, and Model Context Protocol (MCP)
- What ongoing freshness, feedback, and SAP product naming commitments every tutorial author owns

## Prerequisites
- A modern web browser (Chrome, Edge, Safari, or Firefox)
- Interest in authoring or maintaining hands-on tutorials for [developers.sap.com](https://developers.sap.com)

---

### See where tutorials fit in the SAP Developer Center {time=4m}

On the [SAP Developer Center](https://developers.sap.com), tutorials are **hands-on, outcome-driven learning units** designed to take a developer **10 to 30 minutes** from clear prerequisites to a working, verifiable result. Great tutorials do not merely list clicks — they explain *why* each architectural or configuration choice matters alongside *how* to perform it.

:::figure[The SAP Developer Center homepage and Tutorial Navigator at /tutorial-navigator/]{width=90% align=center}
![SAP Developer Center Horizon homepage](01-sap-developer-center-home.png)
![Tutorial Navigator showing filters, search, and learning cards](02-sap-tutorial-navigator.png)
:::

From the homepage, learners open :ui[Tutorial Navigator]{type=link} at `/tutorial-navigator/` or press :kbd[Mod+K] to search across topics, products, and skill levels. Tutorials sit alongside — rather than duplicate — SAP's other developer resources:

| Content Type | Primary Home | Typical Shape | Reader Goal |
|---|---|---|---|
| **Developer Tutorials** | `developers.sap.com/tutorials/<slug>` | 10–30 min guided steps with quizzes, code checks, and expected results | Build muscle memory and understand *why* + *how* end-to-end |
| **Product Documentation** | `help.sap.com` (SAP Help Portal) | Exhaustive conceptual guides, administration manuals, and API references | Look up every parameter, limit, security control, or concept |
| **Reference Samples** | `github.com/SAP-samples` | Complete runnable repositories and starter architectures | Clone, inspect, and adapt working reference code |
{.sortable .filterable}

> [!TIP]
> Link out to SAP Help Portal topics with `:help[...]` when readers need exhaustive reference tables, and keep your tutorial focused on one concrete, testable outcome. Need quick conceptual phrasing? Try :ask[What makes an SAP developer tutorial outcome-driven rather than reference documentation?] right inside the page.

### Navigate tutorials, groups, and missions {time=4m}

Individual tutorials are the building blocks of larger curated learning journeys. Understanding all three catalog levels helps you scope each tutorial cleanly instead of cramming a two-hour workshop into a single file:

- **Tutorial (`/tutorials/<slug>`):** A single, self-contained 10–30 minute unit with its own prerequisites, `###` steps, and server-graded validation rules (`rules.vr`). Note that canonical URLs never end in file extensions.
- **Group (`/tutorials/group-<slug>`):** An ordered cluster of 2–6 related tutorials representing one milestone or chapter inside a broader journey (referenced in Markdown via `:group[<slug>]`).
- **Mission (`/tutorials/mission-<slug>`):** A complete learning path combining tutorials and groups toward a major developer outcome — such as :mission[tutorial-authoring]. Completing every required item in a group or mission automatically rolls up completion credit, awards digital badges, and powers live event scoreboards in **App Space** (`/app-space/`).

:::figure[The Tutorial Authoring mission page at /tutorials/mission-tutorial-authoring]{width=88% align=center}
![Tutorial Authoring Mission overview and curriculum track](04-tutorial-authoring-mission.png)
:::

Every rendered tutorial uses the SAP Horizon theme with automatic glossary tooltips, step pacing, and built-in AI assistance. Explore the five core regions of a live tutorial page below:

![Horizon tutorial page anatomy](03-horizon-tutorial-anatomy.png){hotspots="1:58%,9% 2:45%,26% 3:85%,23% 4:78%,88% 5:96%,85%"}
1. **Section Navigation Bar:** Jump directly between :ui[Overview]{type=tab}, :ui[Prerequisites]{type=tab}, :ui[Steps]{type=tab}, :ui[Resources]{type=tab}, and :ui[Feedback, Issues & Q&A]{type=tab}, or click :ui[Print]{type=button}.
2. **Outcome & Metadata Header:** Displays level, total time, taxonomy tags, `testedWith` version badges, and the bulleted **You will learn** outcomes.
3. **Interactive Steps Sidebar:** Tracks step-by-step completion, validation status, and Picture-in-Picture pop-out mode so learners can keep steps docked beside their IDE.
4. **Knowledge-Graph Related Learning:** Automatically surfaces conceptual peer tutorials and recommended prerequisites based on shared SAP concepts.
5. **Joule Step Assistant (:icon[da]{label="AI Assistant"}):** Opens contextual help scoped to the active step or pre-filled from inline `:ask[...]` prompts.

When you are ready to assemble multiple tutorials into a curated track, see :tutorial[authoring-groups-and-missions].

### Trace the single-repo architecture from GitHub to SAP HANA Cloud {time=5m}

Tutorial Markdown lives in topic repositories inside the [`sap-tutorials`](https://github.com/sap-tutorials) GitHub organization and is built and served dynamically by the `sap-tutorials/tutorials-ims` platform running on **Cloud Foundry runtime on SAP platform** with **SAP HANA Cloud** and the SAP Cloud Application Programming Model (CAP).

::diagram[00-platform-architecture.svg]{alt="Four-stage architecture diagram showing sap-tutorials GitHub single-repo pull requests flowing into tutorials-ims CI parsing and Hugo build, persisted as gzip HTML BLOBs and validation specs in SAP HANA Cloud and CAP, and served to both Horizon human readers and AI coding agents" caption="One Single-Repo pull request powers QA previews, production Horizon pages, and AI agent endpoints" src-dark="00-platform-architecture-dark.svg"}

Under the **Single-Repo Authoring Model**, everything for a tutorial lives side-by-side in one public repository:

```tree
sap-tutorials/<repo>/
  .claude/
    skills/                      # AI authoring, branching, quiz, and freshness skills
  .github/
    workflows/
      tutorial-pr.yml            # Builds /tutorials-qa/<slug> + stages rules.vr secrets
      notify-tutorials-ims.yml   # Publishes /tutorials/<slug> on Squash & Merge
  AGENTS.md                      # Guardrails for AI coding agents
  tutorials/
    <slug>/
      + <slug>.md                # Tutorial source (parser: v2)
      + rules.vr                 # Quiz & codecheck specs (@stored-in-ims on main)
      + 01-screenshot.png        # Relative image assets
```

Every change flows through a single pull request against `main`:

1. Create a feature branch in `sap-tutorials/<repo>` and edit `tutorials/<slug>/<slug>.md`, co-located images, and optional `tutorials/<slug>/rules.vr` side by side.
2. Open a pull request against `main` — `.github/workflows/tutorial-pr.yml` syncs or stages any newly authored quiz answers to SAP HANA Cloud, rewrites them to `@stored-in-ims` on your branch, and builds your QA preview at `/tutorials-qa/<slug>`.
3. After peer review approval, **Squash and merge** into `main` publishes `/tutorials/<slug>` to production.

> [!IMPORTANT]
> Quiz answers never ship to the browser or stay in cleartext on `main`. When you author a new or updated quiz on your PR branch, mark `[x]` or write `###Match` normally — `tutorial-pr.yml` (or SAGE) stages the secret answer to SAP HANA Cloud and rewrites the file on your branch to `@stored-in-ims` before merge.

### Inspect the AI agent surfaces and live tag taxonomy {time=3m optional}

Every tutorial you publish is dual-purpose by design: human developers read it in the Horizon web UI, while AI coding agents (such as Claude Code, OpenCode, Cursor, and GitHub Copilot) consume structured machine-readable endpoints generated from the exact same source:

- **Site-wide LLM Discovery (`/llms.txt`):** Indexes tutorial capabilities and canonical URL patterns for AI assistants.
- **Clean Markdown (`/tutorials/<slug>.md`):** Serves stripped, directive-normalized Markdown with zero HTML chrome for low-token agent context.
- **Downloadable Agent Skill (`/tutorials/<slug>/skill`):** Packages the tutorial into a `SKILL.md` bundle plus an executable `verify.sh` compiled from any `[ASSERT_N]` blocks in `rules.vr`.
- **MCP Server (`/mcp/*` and `/mcp-auth/*`):** Exposes step-by-step tutorial retrieval, tag-filtered search, and authenticated completion tracking over the Model Context Protocol.

Your frontmatter `primary_tag` and `tags` power search, shelves, and MCP discovery, and are validated against the live Semaphore-backed taxonomy endpoint `/build/tags`. If you have `curl` and `jq` installed, you can query the live tag catalog right from your terminal:

```console
$ curl -fsSL https://developers.sap.com/build/tags | jq '.tags | map(select(startswith("tutorial>"))) | .[:5]'
[
  "tutorial>beginner",
  "tutorial>free-tier",
  "tutorial>hana",
  "tutorial>how-to",
  "tutorial>license"
]
```

> [!RESULT]
> The `/build/tags` endpoint returns the live JSON array of governed taxonomy tags — including tutorial tags such as `tutorial>beginner` and `tutorial>how-to` alongside product and platform tags such as `sap-cloud-application-programming-model` and `technology-platform>sap-business-technology-platform`. Start your `tags` array with a level tag (`tutorial>beginner`, `tutorial>intermediate`, or `tutorial>advanced`) and choose `primary_tag` and topic tags from `/build/tags`.

> [!TROUBLESHOOT] What if a product or topic tag I need is missing from `/build/tags`?
> Tags are governed centrally in SAP Semaphore so navigation filters stay consistent across SAP properties. Pick the closest parent product tag from `/build/tags` today and request new taxonomy terms in the **Developer Tutorial Authors** Microsoft Teams channel.

### Review author commitments and support channels {time=4m}

Publishing a tutorial (:tutorial[authoring-publish-tutorial]) is the beginning of its lifecycle, not the end. Every author listed in `author_name` / `author_profile` commits to three ongoing quality standards covered in depth in :tutorial[authoring-lifecycle-and-feedback]:

- **120 / 180-Day Freshness Reviews:** Tutorials declare tested CLI and SDK versions via `testedWith` frontmatter. Automated freshness Signals alert you at **120 days** (review due soon) and **180 days** (stale review required) so you can re-verify steps (:tutorial[authoring-update-tutorial]) or cleanly retire superseded content (:tutorial[authoring-retire-tutorial]).
- **Blind Reader Feedback Replies:** Readers report friction directly from :ui[Feedback, Issues & Q&A]{type=tab}. The platform routes comments to the tutorial owner and lets you send helpful replies back to the learner through a privacy-preserving blind relay — without exposing personal email addresses — or track fixes via GitHub Issues.
- **Approved SAP Product and Service Naming:** Always use current approved names at first mention — keep **SAP Business Technology Platform** (`SAP BTP`) where unchanged, use lowercase qualifiers for platform runtimes and services such as **Cloud Foundry runtime on SAP platform**, **Cloud Foundry environment on SAP platform**, and **PostgreSQL service on SAP platform**, and use **SAP Business AI Platform Developer's Guide** / **SAP Business AI Platform Administration Guide** when citing those former BTP guides.

Use this interactive checklist to confirm you are ready :icon[accept]{label="Ready"} to set up your workspace:

- [ ] Understand how Tutorials (`/tutorials/<slug>`), Groups (`/tutorials/group-<slug>`), and Missions (`/tutorials/mission-<slug>`) fit together
- [ ] Understand how a Single-Repo pull request builds `/tutorials-qa/<slug>`, stages `@stored-in-ims` quiz answers, and publishes `/tutorials/<slug>` on Squash and merge
- [ ] Know where to reach the authoring community (**Developer Tutorial Authors** channel in Microsoft Teams or `thomas.jung@sap.com`)

> [!NOTE]
> Have questions about scoping a new tutorial or migrating an existing topic? Reach out anytime in the **Developer Tutorial Authors** channel in Microsoft Teams or email `thomas.jung@sap.com`. Next, continue to :tutorial[authoring-workspace-setup] to connect your GitHub account, request your author role, and configure Git and VS Code.
