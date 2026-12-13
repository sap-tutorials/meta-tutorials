---
parser: v2
auto_validation: false
time: 20
primary_tag: tutorial>tutorial
tags: [tutorial>beginner, tutorial>tutorial, technology-platform>sap-business-technology-platform]
author_name: Thomas Jung
author_profile: https://github.com/jung-thomas
testedWith:
  "@sap/cds": "10.x"
  node: "22"
---

# Content Reuse and References
<!-- description --> Demonstrate the four content-reuse features available to tutorial authors: `::include` snippets with parameters, smart reference links (`:note`, `:help`, `:api`, `:tutorial`, `:mission`, `:since`), the `testedWith` panel, and `::requires` prerequisite cards.

## You will learn
- How to inline reusable snippet content with `::include[name]{params}`
- How to link to SAP Notes, Help Portal, APIs, missions, and other tutorials with smart reference directives
- How to declare tested tool versions with `testedWith` frontmatter
- How to render a prerequisite card with `::requires`

## Prerequisites
- Basic familiarity with the tutorial markdown structure (see :tutorial[authoring-starter-template])

---

### Step 1: Prerequisites and Versions {time=4m}

The following frontmatter shows how a HANA tutorial could declare a prerequisite:

```yaml
requires:
  - hana-cloud-mission-trial-1
```

The HANA tutorial is a sample reference used to demonstrate prerequisite syntax. Reading this authoring tutorial requires only familiarity with tutorial Markdown.

The tested environment is declared in the `testedWith` frontmatter above — you will see a collapsible "Tested with" panel at the top of the rendered tutorial.

### Step 2: Inline Snippets with Parameters {time=5m}

Reusable snippets let you share common setup steps across tutorials. The snippet below is fetched from the `_snippets/` directory at the root of the source repository.

::include[btp-trial-setup]{region=eu10}

> The `{region=eu10}` parameter substitutes `{{param:region}}` in the snippet with `eu10`.

### Step 3: Smart Reference Links {time=5m}

Reference SAP resources inline without hard-coding URLs:

- SAP Note: :note[2471802] — links to the SAP Note on `me.sap.com`
- Help Portal: :help[cap/docs/about-cap] — links to `help.sap.com/docs/cap/docs/about-cap`
- API reference: :api[cds.ql.SELECT]{lib=cap-node} — links to the CAP Node.js API docs
- Tutorial cross-reference: :tutorial[hana-cloud-mission-trial-1] — links to another tutorial with completion status
- Mission cross-reference: :mission[tutorial-authoring] — links to a mission and resolves its catalog title automatically
- Version badge: :since[CAP 10] — renders an inline version badge

### Step 4: Prerequisite Cards {time=4m}

The `::requires` directive renders a card linking to a prerequisite tutorial.

::requires[hana-cloud-mission-trial-1]

When you are authenticated, the card shows your completion status (Completed, In progress, or Start).

### Step 5: Summary {time=2m}

You have seen how to:

1. Inline reusable snippet content with `::include[name]{params}`
2. Link to SAP Notes, Help Portal, APIs, tutorials, and missions using `:note`, `:help`, `:api`, `:tutorial`, `:mission`, and `:since`
3. Declare tested tool versions with `testedWith` frontmatter
4. Show prerequisite cards with `::requires`
