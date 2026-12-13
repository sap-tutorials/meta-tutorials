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

# Organize Tutorials into Groups, Missions, and Visibility Tiers
<!-- description -->Bundle individual tutorials into thematic Groups and badge-awarding Missions, configure Synthetic vs. Real Groups and Branched Missions, and choose the right visibility tier (`LISTED`, `UNLISTED`, or `ROLE_GATED`).

## You will learn
- How **Groups** (`/tutorials/group-<slug>`) and **Missions** (`/tutorials/mission-<slug>`) differ and how automatic completion rollup tracks learner progress
- When to use **Synthetic (path-as-group)** cards, **Real Groups**, and **Branched Missions** inside a Mission's Completion Paths
- How to control discoverability with `LISTED`, `UNLISTED`, and `ROLE_GATED` (`/tutorials-prerelease/<slug>`) visibility tiers
- How to apply topic slug prefixes, smart cross-reference directives (`:group[...]`, `:mission[...]`), and batch curation specs (`curate_missions_and_groups`)

## Prerequisites
- Completion of :tutorial[authoring-big-picture] and :tutorial[authoring-publish-tutorial]
- Published or planned tutorial slugs in the `sap-tutorials` GitHub organization

---

### Compare Groups and Missions in the catalog {time=3m}

A single tutorial should take 10–30 minutes and teach one coherent task. When your subject spans multiple tutorials, the platform provides two catalog containers — **Groups** and **Missions** — served from SAP HANA via `GET /build/catalog`.

1. Compare how learners experience Groups and Missions across `developers.sap.com`:
   - **Groups (`/tutorials/group-<slug>`):** Thematic, ordered collections of related tutorials (for example, *SAP BTP Security Best Practices*). Groups appear as filtered views in the Tutorial Navigator (`/tutorial-navigator/`) and give learners a clean landing page for a topic cluster without enforcing badge prerequisites.
   - **Missions (`/tutorials/mission-<slug>`):** Structured, end-to-end learning paths composed of one or more **Completion Paths** (such as :mission[tutorial-authoring]). Missions can award digital badges/accomplishments upon completion and power **App Space** live conference experiences (`horizon`, `joule`, and `sapphire` themes with QR-code registration and real-time `/display-app/` leaderboards).

:::figure[A Mission curriculum track at `/tutorials/mission-tutorial-authoring` and a standalone Group landing page at `/tutorials/group-tutorial-authoring-write-update`]{width=95% align=center columns=2}
![Mission curriculum showing ordered Groups and member tutorials](01-mission-curriculum-track.png)
![Group landing page showing ordered tutorials, time estimates, and Start Tutorial actions](02-group-landing-page.png)
:::

2. Understand **automatic rollup completions**:
   - Learners never click a manual "Complete Group" or "Complete Mission" button.
   - Whenever a signed-in learner completes a member tutorial (or an event checkpoint/puzzle), the backend rollup engine automatically evaluates every parent Group and Mission containing that item and records the Group or Mission completion in SAP HANA as soon as all required items are satisfied.

> [!TIP]
> Planning a multi-part curriculum? Draft a quick outline first and review chunking with your Repo Group Owner: aim for 3–6 tutorials per Group or Completion Path so learners can see steady momentum.

:ask[When should I organize my tutorials as a Group instead of a Mission?]

### Design Completion Paths, Synthetic Groups, and Branched Missions {time=4m}

Inside `/admin-ui/`, a Mission's curriculum lives two levels deep: a **Mission** owns one or more ordered **Completion Paths**, and each Completion Path holds ordered **Path Items** (`Tutorial`, `Group`, or `Checkpoint`).

1. Choose between **Synthetic (path-as-group)** cards and **Real Groups** when structuring a Mission page:
   - **Synthetic (path-as-group):** A Completion Path whose Path Items are all of type `Tutorial` renders on `/tutorials/mission-<slug>` as a visual card titled with the Completion Path's own name — without creating a separate `Groups` database record or `/tutorials/group-<slug>` URL. Use this when a grouping only makes sense inside that specific Mission (for example, *"Phase 1: Set Up Your Authoring Workspace"*).
   - **Real Group:** A Path Item of type `Group` references a standalone `Groups` record. The Mission card inherits the Group's title, slug, and member tutorials, and the same Group can be reused across multiple Missions while maintaining its own `/tutorials/group-<slug>` landing page.

2. Design **Branched Missions** when learners can take alternative tracks:
   - Suppose Steps 1–2 of a Mission are shared foundation tutorials, followed by a choice between **CAP Node.js** tutorials or **CAP Java** tutorials before a shared deployment tutorial.
   - Branched Mission alternative groups allow learners to pick **one** of N alternative tutorial groups to satisfy the Mission's completion rollup, rather than forcing a Java developer to complete Node.js steps (for single-tutorial forks, compare in-tutorial `[BRANCH_BEGIN ...]` groups in :tutorial[authoring-create-tutorial]).

```tree
mission: cap-cloud-native-onboarding/
  path-1-foundation/                  # Synthetic (path-as-group)
    + cap-workspace-setup             # Type: Tutorial
    + cap-domain-modeling             # Type: Tutorial
  path-2-runtime-track/               # Branched Mission alt-group (pick 1)
    + group: cap-nodejs-services      # Option A — Real Group (/tutorials/group-cap-nodejs-services)
    + group: cap-java-services        # Option B — Real Group (/tutorials/group-cap-java-services)
  path-3-deployment/                  # Synthetic (path-as-group)
    + cap-mta-deploy                  # Type: Tutorial
```

> [!IMPORTANT]
> Every Path Item in `/admin-ui/` must have an explicit :ui[Type]{type=field} (`Tutorial`, `Group`, or `Checkpoint`) selected **before** choosing the :ui[Task]{type=field} value-help target. Leaving an empty Path Item row with no type blocks publishing with `unknown taskType`.

### Control discovery with Tutorial Visibility Tiers {time=3m}

By default, every merged tutorial is publicly indexed. When you run a private hands-on workshop, an SAP CodeJam, an App Space conference challenge, or an early-adopter preview for an unreleased SAP product feature, a Center Admin can configure the tutorial's **Visibility** tier under :menu[Tutorials > Object Page > Lifecycle] in `/admin-ui/`.

| Visibility Tier | Public Navigator, Search, Sitemaps & RSS | Public URL (`/tutorials/<slug>`) | Pre-Release Surface (`/tutorials-prerelease/*`) | Typical Use Case |
|---|---|---|---|---|
| `LISTED` *(default)* | :icon[accept]{label="Visible"} Visible everywhere | Served (`200 OK`) | Not listed | General-availability developer tutorials, Groups, and Missions |
| `UNLISTED` | Hidden (`private: true`) | Served (`200 OK`) via direct link | Not listed | SAP CodeJam exercises, App Space event tasks, or soft-launched links |
| `ROLE_GATED` | Hidden | Returns `404 Not Found` | Listed at `/tutorials-prerelease/` and served at `/tutorials-prerelease/<slug>` | Embargoed or pre-release product features restricted to authorized reviewers |
{.sortable .filterable}

1. Know what happens behind the scenes when visibility changes:
   - Saving a new visibility tier in `/admin-ui/` automatically dispatches a debounced `slug-targeted` content rebuild with `force-cap-refetch=true` (`--force-cap`), refreshing navigator feeds, RSS, and sitemaps within minutes.
   - For `ROLE_GATED` tutorials, reviewers must hold the **`Tutorials PreRelease`** (DEV) or **`Tutorials PreRelease (Prod)`** (PROD) XSUAA role collection (`Tutorial.PreRelease` scope) in the SAP BTP Cockpit before opening `/tutorials-prerelease/<slug>`.

> [!NOTE]
> Visibility tiers control **published** access, not Pull Request QA previews. Unmerged PR previews always build onto `/tutorials-qa/<slug>`, which requires the **`Tutorials Author`** role collection (`Tutorial.Author` scope).

### Follow slug prefix conventions and smart cross-reference directives {time=3m}

Every Group and Mission requires a lowercase kebab-case `slug` (`[a-z0-9-]`, up to 80 characters) prefixed by its primary technology area so URLs remain predictable across `/tutorials/group-<slug>` and `/tutorials/mission-<slug>`.

| Primary Topic Area | Required Slug Prefix | Example Slug |
|---|---|---|
| SAP Business Technology Platform | `btp-` | `btp-security-best-practices` |
| SAP Cloud Application Programming Model (CAP) | `cap-` | `cap-hana-cloud-quickstart` |
| ABAP Cloud | `abap-` | `abap-rap-transactional-apps` |
| SAP Integration Suite | `integration-` | `integration-event-mesh-patterns` |
| Joule Studio | `joule-` | `joule-agentic-skills-onboarding` |
| SAP Business AI | `ai-` | `ai-core-generative-hub-basics` |
| SAP Build | `build-` | `build-process-automation-starter` |
| Kyma runtime on SAP platform | `kyma-` | `kyma-serverless-microservices` |
{.sortable .filterable}

1. Once a tutorial, Group, or Mission is in the catalog, reference it in your Markdown with **smart directives** instead of hardcoded URLs so titles and learner completion badges resolve automatically:

:::walkthrough
```markdown
## Prerequisites
- ::requires[authoring-workspace-setup]
- ::requires[sage-getting-started]{optional}

---

### Connect your tutorial to the broader learning path {time=2m}

This tutorial belongs to :mission[tutorial-authoring] and builds on :tutorial[authoring-create-tutorial].
For related directive deep dives, explore :group[btp-tutorial-directives]{label="Directive Reference Group"}.
```
1. {2-3} `::requires[slug]` (and `{optional}`) renders rich prerequisite cards showing estimated time and live completion status.
2. {9} `:mission[slug]` and `:tutorial[slug]` resolve canonical catalog titles and link cleanly to `/tutorials/mission-<slug>` or `/tutorials/<slug>`.
3. {10} `:group[slug]{label="..."}` links to `/tutorials/group-<slug>` with an optional custom display label.
:::

> [!TROUBLESHOOT] Build fails with "Mission/Group slug not found in catalog"
> Smart directives `:mission[slug]` and `:group[slug]` validate against the live CAP `/build/catalog` feed during full builds. Merge your individual tutorials first, have a Center Admin create and publish the Group or Mission in `/admin-ui/`, and then add `:group[...]` or `:mission[...]` cross-links in a follow-up PR.

### Prepare a Group or Mission curation spec for Center Admins {time=2m}

Tutorial authors own Markdown and `rules.vr` in GitHub, while **Center Admins** manage catalog entities (`Groups`, `Missions`, `HomepageShelves`, `HomepageForYouCandidates`, and `Concepts`) in SAP HANA.

1. To request a new or updated Group or Mission, prepare a structured specification and share it in the **Developer Tutorial Authors** Microsoft Teams channel, through your Repo Group Owner, or via email to `thomas.jung@sap.com`:

:::walkthrough
```json
{
  "groups": [
    {
      "slug": "cap-service-security",
      "title": "Secure CAP Services on SAP BTP",
      "description": "Protect OData V4 endpoints with XSUAA role collections and row-level restrictions.",
      "tags": ["sap-cloud-application-programming-model"],
      "tutorials": [
        "authoring-create-tutorial",
        "authoring-validation-rules",
        "authoring-publish-tutorial"
      ]
    }
  ]
}
```
1. {3-6} Supply a prefixed lowercase `slug`, concise `title` (<= 120 chars), and 1–2 sentence `description`.
2. {7} Include valid taxonomy tags from `https://developers.sap.com/build/tags`.
3. {8-12} List already-published, lowercase tutorial slugs in exact pedagogical order.
:::

2. Center Admins apply multi-item updates using either the `/admin-ui/` **Groups** / **Missions** tiles (including multi-row mass edit for `status`, `experienceTag`, and `published`) or the batch curation CLI / `/mcp-admin` tool `curate_missions_and_groups`, which previews a field-level diff by default before committing:

```console
$ npm run admin:curate -- --env prod --file changes.json
[dryRun] 1 group to create (cap-service-security, 3 member tutorials). 0 open-draft conflicts.
$ npm run admin:curate -- --env prod --file changes.json --commit
Committed 1 group + audit entry written + debounced catalog-only rebuild scheduled (60s).
```

> [!CAUTION]
> **Never edit repository seed files for catalog curation:** Files like `homepage-shelves-defaults.js` and `scripts/seed-*.cjs` in `tutorials-ims` are cold-start test fixtures only. All ongoing Group, Mission, shelf, and concept changes must go through `/admin-ui/` or `AdminService` batch curation (`curate_missions_and_groups`).

Verify your request against this checklist before handing it to a Center Admin:

- [ ] Every member tutorial is already merged to `main` and live at `/tutorials/<slug>`
- [ ] The proposed Group or Mission `slug` uses an approved topic prefix (`btp-`, `cap-`, `abap-`, `integration-`, `joule-`, `ai-`, `build-`, `kyma-`)
- [ ] You specified whether any visibility overrides (`UNLISTED` or `ROLE_GATED`) or App Space event links are needed
- [ ] All taxonomy tags exist in `https://developers.sap.com/build/tags`
