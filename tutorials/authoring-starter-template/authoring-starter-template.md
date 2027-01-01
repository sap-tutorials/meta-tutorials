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
requires:
  - authoring-big-picture
testedWith:
  "@sap/cds": "10.x"
  node: "22"
---

# Copy-Paste Starter Template and v2 Syntax Cheat Sheet
<!-- description -->Grab a clean, ready-to-paste v2 tutorial Markdown template, frontmatter field reference, directive cheat sheet, and starter rules.vr validation file.

## You will learn
- How to lay out `tutorials/<slug>/<slug>.md`, `rules.vr`, and relative image assets
- What every supported YAML frontmatter key controls (and which automatic features require zero frontmatter)
- How to write clean `###` steps, `{time=Xm optional}` pacing attributes, `skipIf` banners, and flush numbered lists
- Which v2 directives to reach for across UI actions, callouts, code blocks, rich media, content reuse, and synced tabs
- How to pair your Markdown file with a cleartext PR-ready `rules.vr` file

## Prerequisites
- Completion of :tutorial[authoring-big-picture]
- A local clone of your target `sap-tutorials` repository (see :tutorial[authoring-workspace-setup])

---

### Structure your tutorial folder and starter files {time=2m}

Every tutorial in a `sap-tutorials` repository lives inside its own lowercase, hyphenated folder `tutorials/<slug>/`. The directory name and `.md` filename basename **must match identically** (`[a-z0-9-]`) — that basename becomes the public URL `/tutorials/<slug>`.

```tree
tutorials/
  <your-tutorial-slug>/
    + <your-tutorial-slug>.md      # Main tutorial Markdown (parser: v2)
    + rules.vr                     # Server-graded quizzes, code checks & assertions
    + 00-architecture.svg          # Light-mode vector diagram (relative path)
    + 00-architecture-dark.svg     # Optional dark-mode diagram variant
    + 01-verify-service.png        # Numbered screenshots in the same folder
```

Click :icon[copy]{label="Copy"} on the complete starter skeleton below and paste it into `tutorials/<your-tutorial-slug>/<your-tutorial-slug>.md`:

````markdown
---
parser: v2
auto_validation: true
primary_tag: sap-cloud-application-programming-model
tags:
  - tutorial>beginner
  - sap-cloud-application-programming-model
  - technology-platform>sap-business-technology-platform
time: 20
author_name: <YOUR_NAME>
author_profile: https://github.com/<YOUR_GITHUB_HANDLE>
testedWith:
  "@sap/cds": "10.x"
  node: "22"
placeholders: auto
syncTabs: auto
---

# <Action-Oriented Tutorial Title>
<!-- description --><One or two sentences describing the concrete outcome the learner builds and why it matters.>

## You will learn
- How to scaffold and configure `<YOUR_PROJECT_NAME>`
- How to verify the running service locally and inspect its output

## Prerequisites
- Node.js 22 LTS installed locally
- Visual Studio Code with the SAP Cloud Application Programming Model extension

---

### Scaffold the project {time=5m}

1. Open your terminal in Visual Studio Code with :kbd[Mod+`] and initialize the project:

```console
$ cds init <YOUR_PROJECT_NAME>
$ cd <YOUR_PROJECT_NAME>
$ cds watch
```

2. Open `http://localhost:4004` in your browser and click :ui[Service Endpoints]{type=link}.

> [!RESULT]
> The CAP welcome page loads on port `4004` and lists your service metadata links.

### Add a domain entity and verify {time=10m}

1. Create `db/schema.cds`, save the file with :kbd[Mod+S], and confirm `cds watch` reloads automatically.
2. Check each item once verified:

- [ ] `db/schema.cds` compiles with zero warnings
- [ ] `http://localhost:4004` reflects the new entity

> [!TROUBLESHOOT] Port 4004 is already in use
> Stop any other running `cds watch` terminal session, or pass `--port 4005` when starting the local server.

### Explore optional tracing {time=2m optional}

Enable debug output whenever you want to inspect generated queries during local development.
````

### Walk through frontmatter and introduction anatomy {time=4m}

Click each numbered note in the interactive walkthrough below to highlight the corresponding lines of the frontmatter and introduction header:

:::walkthrough
```markdown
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
syncTabs: auto
requires:
  - authoring-big-picture
---

# Build a Cloud Service on Cloud Foundry Runtime on SAP Platform
<!-- description -->Scaffold, test, and verify a Node.js CAP 10 service with OData V4 endpoints in 20 minutes.

## You will learn
- How to scaffold a CAP 10 service with `@sap/cds-dk`
- How to test OData V4 endpoints locally with `cds watch`

## Prerequisites
- Node.js 22 LTS installed locally
- Completion of :tutorial[authoring-big-picture]

---
```
1. {1-19} **YAML Frontmatter Block:** Delimited by `---` lines at the very top of `<slug>.md`; configures parsing, discovery tags, estimated time, attribution, and interactive features.
2. {2-3} **Parser & Server Validation:** Always set `parser: v2`; set `auto_validation: true` whenever `rules.vr` is present alongside `<slug>.md`.
3. {4-8} **Taxonomy Tags (`/build/tags`):** `primary_tag` defines the main topic, and `tags[0]` **must** be `tutorial>beginner`, `tutorial>intermediate`, or `tutorial>advanced`.
4. {9-11} **Integer Time & Author Profile:** `time` is a bare integer in minutes (`20`, never `"20 mins"`), paired with `author_name` and a GitHub `author_profile` URL.
5. {12-18} **Freshness, Placeholders, Sync & Prerequisites:** `testedWith` renders the version badge, `placeholders: auto` turns `<UPPERCASE_TOKENS>` into personalized inputs, `syncTabs: auto` syncs preset option tabs, and `requires` links prerequisite tutorials.
6. {21-22} **Single `# H1` Title & Summary:** Exactly one `#` H1 heading, immediately followed on the next line by `<!-- description -->` and a crisp 1–2 sentence summary.
7. {24-32} **Outcomes, Contiguous Prerequisites & Divider:** `## You will learn` and `## Prerequisites` must each be a contiguous `- ` bullet list (no loose paragraphs!), followed by `---` before your first `###` step.
:::

Use the filterable reference table below whenever you need to check an optional or required frontmatter key:

| Frontmatter Key | Required? | Type / Example | Purpose |
|---|---|---|---|
| `parser` | **Yes** | `v2` | Selects the modern v2 Markdown and directive parser |
| `primary_tag` | **Yes** | `tutorial>tutorial` | Primary catalog & breadcrumb tag; must exist in `/build/tags` |
| `tags` | **Yes** | `[tutorial>beginner, ...]` | Difficulty tag first (`tutorial>beginner\|intermediate\|advanced`), all valid in `/build/tags` |
| `time` | **Yes** | `15` | Integer minutes for total estimated completion time |
| `author_name` | **Yes** | `Thomas Jung` | Displayed author attribution and feedback notification owner |
| `author_profile` | **Yes** | `https://github.com/jung-thomas` | Public GitHub profile URL paired with `author_name` (enforced by lint) |
| `auto_validation` | Optional | `true` | Enables server-side quiz and code-check grading from `rules.vr` |
| `testedWith` | Optional | `{"@sap/cds": "10.x", node: "22"}` | Up to 10 string key/value pairs; renders the **Tested with** badge and feeds freshness Signals |
| `variables` | Optional | Map of variable definitions | Reader-editable or fixed values substituted anywhere via `{{var:name}}` |
| `placeholders` | Optional | `auto` or `[{token, label}]` | Auto-detects `<YOUR_...>` / `<UPPERCASE_TOKEN>` placeholders across code blocks |
| `syncTabs` | Optional | `auto` | Automatically syncs `Node.js`/`Java`, `Trial`/`Enterprise`, and `BAS`/`VS Code` tabs |
| `syncGroups` | Optional | `{db: {label: "DB", values: [...]}}` | Declares custom synced tab keys used via `[OPTION BEGIN [...] sync=db]` |
| `osOverrides` | Optional | `{step-slug: regular}` | Forces a step's `Windows`/`Linux` tabs to stay `regular` (or `os`) instead of the OS picker |
| `requires` | Optional | `[authoring-big-picture]` | Array of prerequisite tutorial slugs surfaced in metadata and knowledge-graph cards |
| `video` | Optional | `{url: "https://...", title: "..."}` | Embeds a 16:9 YouTube player above the steps (do not duplicate with raw `<iframe>`) |
| `communityThreadUrl` | Optional | `https://community.sap.com/...` | Links an official `community.sap.com` discussion thread into **Feedback, Issues & Q&A** |
{.sortable .filterable}

:::figure[Rendered Horizon header showing the collapsible Tested with badge and Prerequisites section]{width=88% align=center}
![Horizon tutorial header with Tested with panel and Prerequisites list](01-tested-with-and-prereqs.png)
:::

> [!IMPORTANT]
> Never invent undocumented frontmatter keys! Glossary hover tooltips render automatically with zero frontmatter configuration, top-level prerequisites use `requires: [<slug>]` (or the leaf directive `::requires[<slug>]` inside step prose), and conditional step skip banners use an HTML comment directly underneath a step heading — never a frontmatter key.

### Format steps, numbered lists, and pacing attributes {time=3m}

Every step after `---` begins with an `###` (H3) heading. Follow these four structural rules so step navigation, progress tracking, and markdown linting stay clean:

1. **Step Pacing & Optional Steps:** Append `{time=5m}` for estimated step duration, or `{time=2m optional}` for bonus exploration steps (at least one step in every tutorial must remain required).
2. **Per-Step Skip-Runs (`skipIf`):** If learners who already completed an earlier setup tutorial can skip a step, place an HTML comment immediately below that `###` heading:

```markdown
### Provision your PostgreSQL instance {time=5m}
<!--
skipIf: "completed:btp-postgres-setup"
skipLabel: "Skip — I already provisioned PostgreSQL service on SAP platform"
skipReason: "You already completed Provision PostgreSQL Service on SAP Platform"
-->
```

3. **Keep Numbered Lists Flush:** Always keep `1.`, `2.`, `3.` at the same column. Never indent `2.` by two or more spaces underneath `1.` (which nests a sublist and triggers `indented-numbered-list-item`). When placing a code fence between numbered items, align or separate it cleanly without breaking numbering.
4. **Never Put H1/H2 Inside Steps:** Reserve `#` for the tutorial title, `##` for `You will learn` and `Prerequisites`, and `###` for steps (or branch sub-steps inside `[BRANCH_BEGIN ...]`).

### Pick the right v2 directive from the cheat sheet {time=4m}

Replace brittle bold text, raw HTML, and manual OS parentheticals with semantic v2 directives. Filter the cheat sheet below by syntax or capability, and open the linked `directive-*` tutorial for live rendered examples:

| Authoring Need | v2 Directive / Syntax | Deep-Dive Reference |
|---|---|---|
| Button, field, tab, or UI link | `Click :ui[Save]{type=button}` (`button \| field \| tab \| link`) | :tutorial[directive-ui-instructions] |
| Menu navigation path | `Select :menu[File > New > Project]` | :tutorial[directive-ui-instructions] |
| OS-adaptive keyboard shortcut | `Press :kbd[Mod+S]` or `:kbd[Mod+Shift+P]` | :tutorial[directive-ui-instructions] |
| Validated SAP UI5 icon | `Click :icon[add]{label="Add"}` | :tutorial[directive-ui-instructions] |
| Pre-filled Joule prompt | `:ask[Why does CAP prefer CQL over raw SQL?]` | :tutorial[directive-ui-instructions] |
| Alerts, results, hints & troubleshooting | `> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!RESULT]`, `> [!HINT]`, `> [!SOLUTION]`, `> [!TROUBLESHOOT] Title` | :tutorial[directive-callouts] |
| Prompt-aware terminal & directory trees | `` ```console `` (`$ ` / `PS> `), `` ```tree ``, `// [!code ++]`, and `:::walkthrough` | :tutorial[directive-code-blocks] |
| Interactive ABAP Cloud & CDS playgrounds | `:::playground{title="..." entity="/DMO/FLIGHT" unit=true}` with AFF fenced files | :tutorial[directive-abap-playground] |
| Interactive SAP Business AI Platform playgrounds | `:::playground{runtime="cap\|python\|platform\|mesh" mode="standard\|notebook\|terminal\|repl"}` | :tutorial[directive-platform-playground] |
| Figures, SVG diagrams, hotspots & sliders | `:::figure[Caption]`, `::diagram[arch.svg]{alt="..."}`, `{hotspots="1:20%,30%"}`, `::compare` | :tutorial[directive-rich-media] |
| Smart links, snippets & prerequisite cards | `:tutorial[slug]`, `:mission[slug]`, `:note[2471802]`, `:help[...]`, `:api[...]{lib=cap-node}`, `:since[...]`, `::include[...]`, `::requires[slug]` | :tutorial[directive-content-reuse] |
| OS variants, synced tabs & branch forks | `[OPTION BEGIN [Windows]]`, `[OPTION BEGIN [Node.js] sync=runtime]`, `[BRANCH_BEGIN ...]` | :tutorial[directive-synced-option-tabs] |
| QA-only reviewer callouts | `:::qa-only[Reason]` blocks and `%%` inline reviewer notes | :tutorial[directive-authoring-aids] |
{.sortable .filterable}

> [!TIP]
> Unsure whether a shortcut or button label follows v2 style? Run the tutorial linter (or use SAGE in VS Code) — advisory rules automatically flag plain `**Save**` clicks and bare OS shortcut strings so you can convert them to `:ui[...]` and `:kbd[Mod+...]`, or try :ask[When should I use synced option tabs versus an in-tutorial branch group?].

### Copy a starter rules.vr validation file {time=2m optional}

Whenever your tutorial sets `auto_validation: true`, create `tutorials/<your-tutorial-slug>/rules.vr` alongside `<your-tutorial-slug>.md`. In `[VALIDATE_N]` and `[CODECHECK_N]`, **`N` is the exact 1-based `###` step number** in your Markdown file.

On a brand-new or updated PR branch, write **real cleartext answers** (`[x]` on correct choices and cleartext `###Match` text). When you push your pull request, `.github/workflows/tutorial-pr.yml` stages the secret answers to SAP HANA Cloud and automatically rewrites them to `@stored-in-ims` on the branch.

```text
[VALIDATE_1]
###Rule
single-choice

###Question
Which command starts the CAP local development server with live reload?

###Match
[ ] cds deploy
[x] cds watch
[ ] cds build --production
[ ] npm init
[VALIDATE_1]

[VALIDATE_2]
###Rule
multiple-choice

###Question
Which two files live side-by-side inside `tutorials/<slug>/` in a Single-Repo tutorial?

###Match
[x] <slug>.md
[x] rules.vr
[ ] package-lock.json
[ ] mta.yaml
[VALIDATE_2]

[VALIDATE_3]
###Rule
exact-match

###Grading
ai-judged

###Question
In your own words, why should tutorial screenshots use relative filenames instead of raw GitHub URLs?

###Match
Relative paths resolve automatically for both PR preview branches on `/tutorials-qa/<slug>` and `main` on `/tutorials/<slug>`, and route through the platform image proxy.
[VALIDATE_3]
```

Use this quick pre-PR checklist before opening your pull request:

- [ ] `parser: v2`, valid `/build/tags` entries, integer `time`, and `author_name` + `author_profile` set
- [ ] `## Prerequisites` contains only a contiguous `- ` bullet list followed by `---`
- [ ] `[VALIDATE_N]` numbers match 1-based `###` step headings and have cleartext `[x]` / `###Match` answers on your PR branch

Need help crafting AI-graded quizzes, `[CODECHECK_N]` exercises, or `[ASSERT_N]` skill checks? Continue to :tutorial[authoring-validation-rules], walk through a full end-to-end build in :tutorial[authoring-create-tutorial], or open your first QA preview PR in :tutorial[authoring-publish-tutorial]. For questions anytime, post in the **Developer Tutorial Authors** channel in Microsoft Teams or contact `thomas.jung@sap.com`.
