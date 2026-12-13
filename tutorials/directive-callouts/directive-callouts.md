---
parser: v2
auto_validation: false
time: 10
primary_tag: tutorial>tutorial
tags: [tutorial>beginner, tutorial>tutorial, technology-platform>sap-business-technology-platform]
author_name: Thomas Jung
author_profile: https://github.com/jung-thomas
---

# Tutorial Callout Enhancements
<!-- description --> Demonstrate every callout the platform renders: plain blockquotes, the five Horizon alerts (NOTE, TIP, IMPORTANT, WARNING, CAUTION), collapsible DETAILS / TROUBLESHOOT / HINT / SOLUTION / RESULT callouts, inline spoilers, a quick-reference intent table, and the `:::type[Title]` directive equivalents.

## You will learn
- Which alert designators the platform recognizes, how they render in SAP Horizon colors, and how to pick by intent rather than loudness
- How to use collapsible DETAILS, TROUBLESHOOT, HINT, SOLUTION, and RESULT callouts without hiding required commands
- How to blur an answer inline with `:spoiler[...]`
- How the `:::type[Title]` directive form maps to the blockquote form

## Prerequisites
- Familiarity with the basic tutorial markdown structure (see :tutorial[authoring-starter-template])

---

### Step 1: Standard alert callouts and visual reference {time=3m}

Choose callouts **by intent, not loudness**. Escalating routine context to `[!WARNING]` or `[!CAUTION]` trains readers to ignore real hazards — reserve amber and red alerts for genuine risk of lost work, broken state, or irreversible changes.

| Markdown syntax | Visual style & icon | Collapsible? | Intended use |
|---|---|---|---|
| `> text` | Neutral border, no alert icon | No | Short aside or quotation without alert emphasis |
| `> [!NOTE]` | Blue info callout | No | Supplementary context that does not interrupt the step flow |
| `> [!TIP]` | Green lightbulb callout | No | Helpful shortcuts, productivity tips, or best practices |
| `> [!IMPORTANT]` | Purple emphasis callout | No | Key requirement or prerequisite detail the reader must not miss |
| `> [!WARNING]` | Amber triangle callout | No | Risk of losing work, misconfiguration, or unexpected behavior |
| `> [!CAUTION]` | Red stop callout | No | Severe, destructive, or irreversible consequences |
| `> [!DETAILS] Title` | Neutral disclosure header | Yes (closed) | Optional deep-dives or long configs (**title required**; never hide a step's only command inside a closed callout) |
| `> [!DETAILS+] Title` | Neutral disclosure header | Yes (open) | Supporting detail useful on a first pass that readers can collapse (**title required**) |
| `> [!TROUBLESHOOT] Title` | Wrench disclosure + index entry | Yes (closed) | Common error fixes; automatically listed in the tutorial's bottom Troubleshooting index |
| `> [!RESULT]` | Checkmark outcome callout | No | Expected output immediately after an action (defaults to "You should see") |
| `> [!HINT]` | Progressive hint disclosure | Yes (sequential) | Exercise hints that unlock one at a time in step order |
| `> [!SOLUTION]` | Solution disclosure | Yes (closed) | Complete exercise answer placed at the end of a step |
{.sortable .filterable}

:::figure[Standard Horizon alert callouts with icons and semantic colors]{width=90% align=center}
![Standard Horizon alert callouts rendered in a tutorial step](01-horizon-callouts.png)
:::

A plain blockquote (`>`) adds quiet visual separation with no icon, while the five standard Horizon alerts (`NOTE`, `TIP`, `IMPORTANT`, `WARNING`, `CAUTION`) are non-collapsible and pair semantic color with an icon:

> Plain blockquotes work well for brief neutral asides or quoted output summaries that do not call for an alert banner.

> [!NOTE]
> This is a note. Use it for supplementary information that doesn't interrupt the flow.

> [!TIP]
> This is a tip. Use it for helpful shortcuts or best practices.

> [!IMPORTANT]
> This is important. Use it for key information the reader must not miss.

> [!WARNING]
> This is a warning. Use it when the reader could lose work or cause unexpected behavior.

> [!CAUTION]
> This is a caution. Use it for severe or irreversible consequences.

Any alert type accepts an optional title after the designator:

> [!NOTE] Custom heading
> This note has a custom heading above its body text.

### Step 2: DETAILS callouts {time=1m}

`DETAILS` creates a collapsible disclosure section. A title is **required** (omitting it fails the build). By default the section starts closed; append `+` to start it open. Never place a step's only executable command inside a closed `[!DETAILS]` or `[!TROUBLESHOOT]` callout — the tutorial linter warns when required commands are hidden from view.

> [!DETAILS] Closed by default — click to expand
> This content is hidden until the reader clicks the heading.
>
> It can contain multiple paragraphs, lists, and code blocks.
>
> ```yaml
> key: value
> ```

> [!DETAILS+] Open by default — click to collapse
> This content is visible immediately. Use `+` when the reader is likely to need the
> content on a first pass but it would clutter the step if always-visible.

### Step 3: TROUBLESHOOT callouts {time=1m}

TROUBLESHOOT callouts are collapsible and contribute to the auto-generated troubleshooting
index at the bottom of the tutorial. A title is optional but recommended.

> [!TROUBLESHOOT] `cds watch` exits immediately with "No service definition found"
> Ensure at least one `.cds` file in `srv/` contains a `service` definition. Check that
> `package.json` lists the correct `cds.roots` paths.
>
> ```bash
> ls srv/*.cds
> ```
>
> If the folder is empty, you may have cloned the wrong branch.

> [!TROUBLESHOOT] Port 4004 is already in use
> Another `cds watch` process is running. Kill it first:
>
> ```bash
> npx kill-port 4004
> ```

### Step 4: RESULT callouts {time=1m}

RESULT marks the expected outcome after completing an action. It has a default title of
"You should see" and a checkmark icon. Place it immediately after the action step.

Run the build:

```bash
npm run build
```

> [!RESULT]
> The terminal prints `Build succeeded` and exits with code 0. The `dist/` folder now
> contains `index.html`.

You can also provide a custom title:

> [!RESULT] Terminal output
> ```text
> ✓ 3 tests passed
> ```

> [!NOTE]
> Automatic verification links (`assert-link`) for RESULT callouts are handled separately through `[ASSERT_N]` blocks in `rules.vr`.

### Step 5: HINT and SOLUTION callouts {time=2m}

Multiple HINT callouts in the same step unlock one at a time — the reader must open the
first before the second becomes visible. Place SOLUTION at the end of the exercise.

**Exercise:** What CAP annotation marks a service endpoint as read-only?

> [!HINT]
> Look at the service definition in `srv/cat-service.cds`.

> [!HINT]
> The annotation starts with `@readonly`.

> [!HINT]
> It is placed before the entity projection inside the `service` block.

> [!SOLUTION]
> Add `@readonly` before the entity projection:
>
> ```cds
> service CatalogService {
>   @readonly entity Books as SELECT from my.Books;
> }
> ```

### Step 6: Inline spoilers and directive syntax {time=1m}

Use `:spoiler[text]` to blur an answer inline — useful for quiz-style prompts:

Which SAP framework is used to build cloud-native business applications? :spoiler[CAP (Cloud Application Programming Model)]

In plain-text contexts (MCP tool, email) the spoiler renders as `||CAP (Cloud Application Programming Model)||`.

The `:::details[Title]` directive syntax is equivalent to `> [!DETAILS] Title` and is
useful when the body contains content that is awkward inside a `>` blockquote:

:::details[Full configuration file]
```yaml
cds:
  requires:
    db:
      kind: hana
  features:
    ieee754compatible: true
```
:::

### Step 7: Directive equivalents for HINT and SOLUTION {time=1m}

All collapsible callout types have a `:::type[Title]` directive equivalent. This form is
interchangeable with the blockquote form.

:::hint[Need a hint?]
Check the CAP documentation for `cds.ql` query examples.
:::

:::solution[Full solution]
```js
const books = await SELECT.from('my.Books').where({ author_ID: authorId })
```
:::

:::troubleshoot[Module not found: @sap/cds]
Run `npm install` to restore node_modules, then verify `@sap/cds` is listed in
`dependencies` (not `devDependencies`) in `package.json`.
:::

:::result
The application starts without errors and the terminal shows `Server is listening on port 4004`.
:::
