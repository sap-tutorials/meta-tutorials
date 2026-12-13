---
parser: v2
auto_validation: true
primary_tag: tutorial>tutorial
tags:
  - tutorial>beginner
  - tutorial>tutorial
  - technology-platform>sap-business-technology-platform
time: 10
author_name: Thomas Jung
author_profile: https://github.com/jung-thomas
syncGroups:
  workflow:
    label: Authoring Workflow
    values:
      - Single-Repo
      - Legacy Dual-Repo
---

# Abandon a Draft, Move, or Retire a Tutorial Safely
<!-- description -->Decide when to update a tutorial in place versus retiring it, cleanly abandon unpublished QA drafts, retire obsolete tutorials with `301` redirects, or migrate tutorials across `sap-tutorials` repositories with zero downtime.

## You will learn
- Why **updating in place** (:tutorial[authoring-update-tutorial]) beats deleting whenever the underlying SAP capability still exists
- How to abandon an unpublished QA draft in **Single-Repo** (`#1729`) vs. unmigrated **Legacy Dual-Repo** repositories
- When to post a soft-deprecation notice vs. executing a full hard retirement with a `301` redirect (`LegacyRedirects` or `Tutorials` redirect target)
- How to move a tutorial to another `sap-tutorials` repository without changing its `slug` or causing a `404` outage window

## Prerequisites
- Completion of :tutorial[authoring-publish-tutorial] and :tutorial[authoring-update-tutorial]
- Write or pull-request access to the relevant repository in the `sap-tutorials` GitHub organization

---

### Decide whether to update in place, soft-retire, or hard-retire {time=2m}

Published tutorial URLs (`/tutorials/<slug>`) are durable public contracts linked from SAP Help Portal, SAP Learning Journeys, SAP Community blog posts, Missions, Groups, AI coding agents, and external search engines. Before deleting a tutorial, always check whether **updating in place** is the better choice.

1. Use this decision matrix to pick the safest lifecycle path:

| Scenario | Recommended Action | URL & Completion Impact |
|---|---|---|
| CLI flags, screenshots, UI labels, or SDK versions changed, **but the topic still applies** | **Update in place** (:tutorial[authoring-update-tutorial]) — keep the exact same `slug` | Zero broken links; existing Group/Mission memberships and learner completions stay intact |
| You started a new tutorial on a PR branch (QA preview only) and decided not to publish it | **Abandon unpublished QA draft** (Step 2) | Never published to `/tutorials/<slug>`; no redirect needed |
| A service or feature is deprecated with a grace period and external docs still link to it | **Soft-retire** with an intro deprecation banner (Step 3A) | Page stays live (`200 OK`) with zero steps while steering readers to the successor tutorial |
| A product/feature is permanently decommissioned or consolidated into an existing tutorial | **Hard-retire** folder in Git + configure **`301` redirect** (Step 3B) | Slug marked `RETIRED` in manifest; Center Admin `301` redirects traffic to the successor |
| Topical ownership moved to a different `sap-tutorials` repository | **Zero-downtime repo migration** keeping the identical `slug` (Step 4) | URL `/tutorials/<slug>` never changes and never `404`s when merged in the right order |
{.sortable .filterable}

> [!IMPORTANT]
> **Never delete and recreate under a new slug just to modernize content!** Changing a published tutorial's slug breaks inbound bookmarks, orphans analytics history, and forces Group/Mission edits (:tutorial[authoring-groups-and-missions]). Rewrite the content inside the existing `tutorials/<slug>/<slug>.md` file instead.

:ask[What happens to a Mission if one of its member tutorials is deleted without updating the Mission first?]

### Abandon an unpublished QA draft {time=2m}

If a tutorial has **never been merged to `main`** in the public repository, it has no production URL, no learner completions, and no catalog dependencies. How you discard the draft depends on your repository's authoring workflow:

[OPTION BEGIN [Single-Repo] sync=workflow]
In migrated Single-Repo repositories (`#1729`), QA previews (`/tutorials-qa/<slug>`) are built directly from your open Pull Request branch — `main` was never modified:

1. Open your Pull Request on `https://github.com/sap-tutorials/<repo>/pulls`.
2. Add a brief comment explaining why the draft is being closed (for example, *"Superseded by `authoring-validation-rules`"*).
3. Click :ui[Close pull request]{type=button}, then click :icon[delete]{label="Delete branch"} :ui[Delete branch]{type=button}.

> [!RESULT]
> Production (`main`) remains completely untouched, and any pre-publish quiz answers staged for the draft slug (`#3420`) remain inert without ever entering the live catalog.
[OPTION END]
[OPTION BEGIN [Legacy Dual-Repo] sync=workflow]
In repositories not yet migrated to Single-Repo, your unpublished QA draft was merged into the private `sap-tutorials/<repo>-Contribution` repository while the public `sap-tutorials/<repo>` repository never received it:

1. Create a cleanup branch in `sap-tutorials/<repo>-Contribution` and remove `tutorials/<slug>/` (`<slug>.md`, images, and `rules.vr`).
2. Open and merge that cleanup Pull Request into `<repo>-Contribution` so the QA preview channel no longer builds the abandoned draft.
[OPTION END]

### Soft-retire or hard-retire a published tutorial with a 301 redirect {time=4m}

When a published tutorial genuinely reaches end-of-life, choose between a temporary **soft-deprecation notice** or a **hard retirement** paired with a `301` redirect.

1. **Option A — Soft-deprecation notice (grace-period sunset):**
   - If you need a short transition window while external teams update links, edit `tutorials/<slug>/<slug>.md` to remove the bullet items under `## You will learn` and `## Prerequisites` and remove all `###` steps, leaving a clear `> [!WARNING]` notice in the introduction pointing to `` `:tutorial[<successor-slug>]` ``.
   - Because empty `## You will learn`, `## Prerequisites`, and step-navigation chrome automatically hide in `parser: v2`, learners see a clean, focused redirect callout.

2. **Option B — Hard retirement (permanent removal + `301` redirect):**
   - **Check parent Groups, Missions, and traffic first:** In [SAGE](https://developers.sap.com/api-docs/sage/) (`AuthorTutorialParents`) or with your Repo Group Owner / Center Admin, confirm the tutorial is removed from every active **Group** and **Mission** (:tutorial[authoring-groups-and-missions]) and check whether the slug has active learner traffic.
   - **Delete the entire tutorial directory in Git:**

[OPTION BEGIN [Single-Repo] sync=workflow]
Open a single Pull Request on `sap-tutorials/<repo>` deleting the entire `tutorials/<slug>/` directory — `<slug>.md`, every image asset, and `rules.vr` together:

```tree
tutorials/
  - legacy-service-setup/
    - legacy-service-setup.md        # deleted
    - rules.vr                       # deleted in the same PR
    - 01-screen.png                  # deleted
```
[OPTION END]
[OPTION BEGIN [Legacy Dual-Repo] sync=workflow]
Open two Pull Requests: one on `sap-tutorials/<repo>` deleting `tutorials/<slug>/` (`<slug>.md` and images), and a companion PR on `sap-tutorials/<repo>-Contribution` deleting `tutorials/<slug>/` including `rules.vr`.
[OPTION END]

:::figure[Pull Request cleanly removing an obsolete tutorial directory (`<slug>.md`, `rules.vr`, and screenshots) in one atomic change]{width=95% align=center}
![GitHub Pull Request Files Changed view showing deleted tutorial markdown, rules.vr, and image files](01-pr-retire-files.png)
:::

3. **Coordinate the `301` redirect before or immediately upon merge:**
   - Write `retires <slug>` in your PR description and name the successor tutorial (or SAP Help Portal / SAP Community destination).
   - Post the PR link and target URL in the **Developer Tutorial Authors** Microsoft Teams channel (or notify your Repo Group Owner / `thomas.jung@sap.com`).
   - Once the PR squash-merges and `rebuild-content.yml` completes, the publish pipeline marks the slug `RETIRED` (`INACTIVE`). A Center Admin configures a permanent `301` redirect either on the `INACTIVE` tutorial record in :menu[Admin UI > Tutorials] (`redirectTo` pointing to an `ACTIVE` tutorial, or `redirectUrl` pointing to an allowlisted `https://` SAP documentation host, `#2690`) or via `LegacyRedirects` under :menu[Admin UI > Operations] — ensuring learners and search engines never hit a dead `404`!

> [!WARNING]
> Deleting `tutorials/<slug>/` without removing the tutorial from parent Groups/Missions or setting up a `301` redirect for high-traffic URLs leaves learners facing a `404 Not Found` page. Always coordinate with a Center Admin when retiring a popular tutorial.

### Move a tutorial to another sap-tutorials repository without downtime {time=2m optional}

Sometimes a tutorial stays active, but its topical home shifts — for example moving from a general BTP repository into a dedicated CAP or ABAP Cloud repository. Because tutorial URLs (`/tutorials/<slug>`) depend only on the **slug** and not on the GitHub repository name, you can migrate a tutorial across repositories with **zero broken links and zero downtime**.

1. Coordinate with the Repo Group Owners of both the **destination** and **source** repositories, and keep the **exact same lowercase `slug`** (`tutorials/<slug>/<slug>.md`).

2. Execute the two-PR migration in strict **destination-first** merge order:

:::walkthrough
```bash
# 1. Copy the intact slug folder into a branch of the destination repository
cp -R ../source-repo/tutorials/cap-service-security tutorials/cap-service-security
git add tutorials/cap-service-security
# 2. Open and merge the destination PR FIRST, then merge the source-repo deletion PR
```
1. {1-3} Copy `<slug>.md`, all relative images, and `rules.vr` into `tutorials/<slug>/` on a branch in the destination repository (if `rules.vr` has stored answers, hydrate them first via SAGE or re-mark `[x]` / `###Match` on the destination PR branch so answers stay synced).
2. {4} Squash-merge the **destination** repository PR **first** and wait ~2 minutes for the rebuild to succeed; **only then** merge the **source** repository deletion PR so `/tutorials/<slug>` never experiences a `404` gap!
:::

> [!TROUBLESHOOT] Duplicate slug warning while both PRs are open
> Slug uniqueness is enforced org-wide across `sap-tutorials`. Having the destination addition PR and the source deletion PR prepared side-by-side — then merging the destination PR followed immediately by the source deletion PR — keeps the overlap window to minutes and increments the production `ContentManifest` cleanly without ever dropping the slug from `GET /content/hashes`.

Complete this safety checklist before retiring or moving any published tutorial:

- [ ] Confirmed whether **updating in place** (:tutorial[authoring-update-tutorial]) could solve the problem without retiring the slug
- [ ] Verified the tutorial is removed from all active **Groups** and **Missions** (:tutorial[authoring-groups-and-missions]) before hard retirement
- [ ] Included `<slug>.md`, all images, and `rules.vr` in the deletion PR with `retires <slug>` noted in the PR description
- [ ] Coordinated a `301` redirect (`redirectTo`, `redirectUrl`, or `LegacyRedirects`) with a Center Admin via the **Developer Tutorial Authors** Microsoft Teams channel or `thomas.jung@sap.com`
- [ ] For cross-repo moves, kept the identical lowercase `slug` and merged the **destination** PR **before** the **source** deletion PR
