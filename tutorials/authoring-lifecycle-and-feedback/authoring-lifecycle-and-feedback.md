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
testedWith:
  "@sap/cds": "10.x"
  node: "22"
communityThreadUrl: https://community.sap.com/
---

# Manage Tutorial Reviews, Freshness, and Learner Feedback
<!-- description -->Keep your published SAP developer tutorials accurate and high-converting using SAGE's 120/180-day review workflow, corpus-grounded freshness checks, learner friction heatmaps, and privacy-preserving blind feedback replies.

## You will learn
- How the **120/180-day review lifecycle** works and how to mark tutorials reviewed (`reviewTutorial`) or snooze reminders (`snoozeTutorial`) in SAGE
- How `testedWith` frontmatter, the **Freshness Detector**, and **Signed Provenance** keep CLI commands and SAP product names current
- How SAGE's **Learner Friction Heatmap** surfaces step drop-offs and quiz retry spikes so you can add targeted `> [!TROUBLESHOOT]` guidance
- How to respond across all three learner feedback channels (`#3149`) — including anonymous blind email replies (`replyToFeedback`), GitHub Issues, and SAP Community Q&A — and hand over ownership cleanly

## Prerequisites
- Completion of :tutorial[sage-getting-started] and :tutorial[authoring-publish-tutorial]
- The **`Tutorials Author`** role collection (`Tutorial.Author` scope) assigned to your SAP account for [SAGE](https://developers.sap.com/api-docs/sage/)

---

### Track the 120/180-day review lifecycle in SAGE {time=3m}

Publishing a tutorial (:tutorial[authoring-publish-tutorial]) is the beginning of its lifecycle. Because cloud services, CLIs, and UIs evolve continuously, every published tutorial follows a **120/180-day review cadence** managed directly inside **SAGE** (`https://developers.sap.com/api-docs/sage/`) under :menu[SAGE > My Tutorials] — replacing the retired legacy standalone dashboard.

1. Open [SAGE](https://developers.sap.com/api-docs/sage/) and switch to the :ui[My Tutorials]{type=tab} panel (powered by `AuthorService.MyOwnedTutorials` and `MyAuthoredTutorials`, plus optional watch-list tracking via the :icon[inspect]{label="Watch Tutorial"} `toggleMonitor` toggle).

2. Inspect how tutorial lifecycle states progress over time based on `daysSinceReview`:

| Lifecycle State | Window (`daysSinceReview`) | Automated Reminder Cadence | Owner Action in SAGE |
|---|---|---|---|
| **In Production** | `0–119` days | None — tutorial is current | Monitor learner feedback and open GitHub issues |
| **Needs-Review** | `>= 120` days | Automated review reminders begin (`notificationNumber` increments) | Walk through every step, then click :ui[Mark Reviewed]{type=button} (`reviewTutorial`) or open an update PR (:tutorial[authoring-update-tutorial]) |
| **Revision-In-Progress** | Active PR / snoozed window | Reminders paused until `notificationDate` | Use :ui[Snooze]{type=button} (`snoozeTutorial`, e.g. `30` days) while waiting on a product release or PR review |
| **Overdue Escalation** | `>= 180` days | Escalated to Repo Group Owner & Center Admin | Refresh immediately, hand over to an active owner, or retire safely (:tutorial[authoring-retire-tutorial]) |
{.sortable .filterable}

3. Understand what the two review actions record in SAP HANA (`TutorialMeta`):
   - **Mark Reviewed (`reviewTutorial`):** Sets `reviewedDate` to the current timestamp, resets `notificationNumber` to `0`, and clears active reminder dates. Only click :ui[Mark Reviewed]{type=button} after verifying the tutorial steps still succeed end-to-end!
   - **Snooze (`snoozeTutorial`):** Advances `notificationDate` by the requested number of `days` (default `30`) when you are actively revising a tutorial and want to pause duplicate email nudges.

:ask[How does SAGE determine which tutorials appear in My Tutorials vs. my personal watch list?]

### Ground technical accuracy with Freshness Detector and Signed Provenance {time=3m}

Beyond calendar reminders, the platform proactively audits tutorial Markdown (`ContentFiles.sourceContent`) for technical drift, deprecated CLI flags, and SAP Naming Center updates (`#3384`).

1. Declare the exact tool and SDK versions you verified in your `<slug>.md` YAML frontmatter using `testedWith` (up to 10 key-value string pairs), alongside an optional `communityThreadUrl`:

:::walkthrough
```yaml
testedWith:
  "@sap/cds": "10.x"
  node: "22"
  cf-cli: "8.x"
communityThreadUrl: https://community.sap.com/
```
1. {1-4} `testedWith` renders a visible **Tested with** badge on your tutorial header and anchors automated freshness checks to explicit SDK/CLI versions.
2. {5} `communityThreadUrl` (must use `https://community.sap.com/...` or `https://pages.community.sap.com/...`) links the bottom SAP Community Q&A button to a dedicated discussion thread.
:::

2. Review how two platform trust signals build on this metadata:
   - **Corpus-Grounded Freshness Detector:** Compares commands, APIs, and product terminology in your tutorial against embedded SAP documentation and release notes (`freshness-corpus-embedding-job`), flagging deprecated CLI flags (such as legacy `cf push` hostname flags or outdated `cds` commands) and naming drift right inside SAGE (:tutorial[sage-agentic-authoring-and-studios]).
   - **Signed Provenance Envelope (`#2245`):** When enabled, the platform exposes an Ed25519-signed provenance attestation at `/content/tutorials/<slug>/provenance` (verifiable against `/.well-known/tutorial-provenance/jwks.json`) capturing content hashes, review freshness, and `testedWith` declarations for AI agents and enterprise consumers.

> [!TIP]
> Press :kbd[Mod+Shift+P] in your editor or open SAGE's Naming & Freshness audit (`AuthorService.auditMarkdownNaming`) before submitting a PR to catch deprecated CLI flags and unapproved product names automatically.

### Diagnose learner drop-offs with the Friction Heatmap {time=3m}

Even when every command is technically valid, learners may get stuck on an implicit prerequisite, a subtle permission error, or an ambiguous quiz question. SAGE's **Learner Friction Heatmap** surfaces exact trouble spots using privacy-safe aggregate views (`AuthorTutorialEngagement`, `ValidateAnswerSubmissions`, and `CodeCheckSubmissions`).

1. Open a tutorial inside :menu[SAGE > Analytics & Friction] to inspect step-by-step telemetry:
   - **Step Drop-Off Rate:** Steps where a disproportionate share of learners stop progressing compared to adjacent steps.
   - **Quiz & CodeCheck Retry Spikes:** Steps with high `fail` or `partial` verdict ratios on `[VALIDATE_N]` or `[CODECHECK_N]` blocks.
   - **Branch & OS Performance:** Aggregated completion ratios across OS tabs and `[BRANCH_BEGIN]` tracks (`AnalyticsBranchPerformance`).

2. Turn every friction hotspot into self-service recovery right inside that step using collapsible `> [!TROUBLESHOOT]` callouts and progressive `> [!HINT]` blocks:

```markdown
> [!TROUBLESHOOT] Deployment fails with "403 Forbidden" on Cloud Foundry space
> Confirm your user holds the **Space Developer** role in the target SAP BTP subaccount space (`cf target`), then re-run `cf deploy`.
```

> [!RESULT]
> Every `> [!TROUBLESHOOT] Title` callout renders collapsed inline where the error occurs **and** automatically registers an entry in the **Troubleshooting** index at the bottom of the published tutorial!

> [!NOTE]
> Learner privacy is enforced by design (`#3330`): `AuthorService.TaskRecords` strips `user` references and personal `progressNote` fields, so authors see actionable aggregate signals without ever accessing individual learner identities.

### Respond to learner feedback, GitHub issues, and SAP Community Q&A {time=4m}

Every published Horizon tutorial footer provides three complementary channels (`#3149`) so learners can rate content, report bugs, or ask architectural questions without exposing personal data.

:::figure[Published Horizon tutorial footer showing private star/comment feedback with blind reply opt-in, GitHub issue reporting, and SAP Community Q&A]{width=95% align=center}
![Bottom section of a published tutorial showing star ratings, blind email reply opt-in checkbox, open GitHub issue link, and SAP Community Q&A button](01-tutorial-feedback-and-contributors.png)
:::

1. **Private Star & Comment Feedback with Blind Email Reply (`#3149`):**
   - Learners can submit a 1–5 star rating and comment on any tutorial. Learner identity is **never** displayed to authors or admins (`TutorialFeedback` projects `replyEligible`, `authorReply`, `repliedAt`, and `repliedBy` while hiding the internal `relay` association).
   - When a signed-in learner checks :ui[Allow the tutorial author to send me a blind reply via email]{type=field}, the feedback row shows `replyEligible: true`.
   - From SAGE (for tutorials you own) or `/admin-ui/#feedback/list` (for Center Admins), click :icon[feedback]{label="Reply to Feedback"} :ui[Reply to Feedback]{type=button} (`replyToFeedback`, up to 2,000 characters). The backend resolves the learner's email internally, sends your reply through the platform mail relay, records an audit event, and stores your reply text on the feedback row — all without ever revealing the learner's name or email address!

2. **GitHub Issues on `sap-tutorials/<repo>` (Content Bugs):**
   - Clicking :ui[Open Issue]{type=link} opens a pre-populated issue on the tutorial's source repository.
   - Aim to acknowledge or resolve content issues (broken commands, outdated screenshots, unclear wording) within **2 business days**.
   - If a learner reports a platform-wide rendering or infrastructure bug rather than a tutorial content error, re-file it in `sap-tutorials/tutorials-ims` with the `platform` label and link it before closing the repo issue.

3. **SAP Community Q&A (Conceptual & Adaptation Questions):**
   - Clicking :icon[discussion]{label="Ask the Community"} :ui[Ask on SAP Community]{type=link} routes "how do I adapt this for my landscape?" discussions to SAP Community (or straight to your custom `communityThreadUrl` when set in frontmatter) so answers benefit every future developer.

### Hand over tutorial or repository ownership cleanly {time=2m optional}

Role changes happen naturally. Never leave a published tutorial orphaned — hand over ownership explicitly so 120-day review reminders, blind feedback replies, and GitHub issues reach an active maintainer.

1. **Transferring individual tutorials:**
   - Open a Pull Request on `sap-tutorials/<repo>` updating both `author_name` and `author_profile` (`https://github.com/<new-owner-handle>`) in `<slug>.md` YAML frontmatter.
   - Always keep `author_profile` populated alongside `author_name` (`#2181`) so the published byline links to the maintainer's GitHub profile and avatar.

2. **Transferring Repository Group Owner responsibility:**
   - Open a PR against `sap-tutorials/tutorial-checker` updating `data/repository.owner.json` with the incoming owner's GitHub `name` and SAP `email`:

```json
{
  "abap-platform": {
    "name": "new-owner-github-handle",
    "email": "new.owner@sap.com"
  }
}
```

   - Notify a Center Admin via the **Developer Tutorial Authors** Microsoft Teams channel or `thomas.jung@sap.com` so they can update the corresponding owner record under :menu[Admin UI > Accounts] and assign the **`Tutorials Author`** BTP role collection to the incoming owner.

Use this recurring maintenance checklist to keep your portfolio healthy across :mission[tutorial-authoring]:

- [ ] Zero tutorials in :menu[SAGE > My Tutorials] sitting overdue past 120 days without review or snooze
- [ ] `testedWith` frontmatter reflects current SDK/CLI versions with zero deprecated CLI lint warnings
- [ ] High-friction steps identified in SAGE include collapsible `> [!TROUBLESHOOT]` guidance
- [ ] Eligible learner feedback (`replyEligible: true`) and open GitHub issues receive timely responses
- [ ] Any role change updates both `<slug>.md` frontmatter and (for repo owners) `repository.owner.json`
