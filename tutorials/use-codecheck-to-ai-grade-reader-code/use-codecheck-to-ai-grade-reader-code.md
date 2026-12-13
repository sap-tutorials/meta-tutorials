---
parser: v2
auto_validation: true
primary_tag: tutorial>tutorial
tags: [tutorial>intermediate, tutorial>tutorial, technology-platform>sap-business-technology-platform]
time: 15
author_name: Thomas Jung
author_profile: https://github.com/jung-thomas
---

# Use [CODECHECK_N] to AI-grade your reader's code

<!-- description -->Add a single block to your rules.vr file and an LLM will grade pasted or uploaded code against your reference solution — better than exact-match, kinder than no validation at all.

## You will learn

- What the `[CODECHECK_N]` directive does
- How to write the `rules.vr` block (`###Goal`, `###Language`, `###Hints`, `###ReferenceSolution`) and how `@stored-in-ims` protects solutions in single-repo authoring
- How to opt a step into single or multi-file uploads (`###AllowFileUpload` and `###Files`) and supply shared `[GRADING_CONTEXT]`
- How to test AI code-check (both paste and file upload) live on this page

## Prerequisites

- A tutorial repository under `sap-tutorials` (in single-repo topics, `tutorials/<slug>/rules.vr` lives side-by-side with `<slug>.md`; unmigrated topics continue to use their `*-Contribution` sibling repository)
- Familiarity with [validation rules (`rules.vr`)](/tutorials/authoring-validation-rules)
- An admin who can flip `ChatSettings.codeCheckEnabled` if it's off

---

### What the [CODECHECK_N] directive does {time=2m}

When you tag a step with `[CODECHECK_N]`, the platform renders a code-check widget at the bottom of that step. By default, it shows a paste-code text area; when you opt in with `###AllowFileUpload` or `###Files`, it also enables a :ui[Choose file]{type=tab} tab so learners can select up to 5 UTF-8 source or configuration files (up to 20 KB total) instead of copying and pasting. Uploaded files are scanned through the SAP BTP Malware Scanning Service before AI grading.

The reader submits their solution, and an LLM grades the answer against a goal and reference solution you supply. The grader returns inline feedback — what the reader got right, what's missing, and actionable suggestions — without ever revealing the reference solution itself.

This sits between two extremes. Exact-string matching is too strict for real code (whitespace, variable names, equivalent constructs all vary). Skipping validation entirely teaches nothing. AI grading lands in the middle: the reader gets feedback shaped by your intent, not your literal characters.

The feature is gated by `ChatSettings.codeCheckEnabled`. If your platform admin has it off, the step renders normally and the widget is disabled.

### The rules.vr block format {time=4m}

In the single-repo workflow, `tutorials/<slug>/rules.vr` sits right next to `<slug>.md` in the public repository (legacy topics not yet migrated still fall back automatically to their companion `-Contribution` repository; see :tutorial[authoring-validation-rules]). Set `auto_validation: true` in `<slug>.md` frontmatter whenever `rules.vr` is present. The number after `CODECHECK_` matches the 1-based `###` step number it applies to. Here's the canonical shape on your pull-request branch:

```text
[CODECHECK_3]
###Goal
A description of what the reader is supposed to write, in your own words. The AI uses this to grade. Be specific.

###Language
cds

###Hints
- First hint, shown progressively
- Second hint
- Third hint

###AllowFileUpload
true

###Files
- db/schema.cds (required)
- srv/cat-service.cds (optional)

###ReferenceSolution
entity Books : managed {
  key ID : Integer;
  title  : localized String(111);
}
```

Each section pulls its weight:

- `###Goal` is the rubric the AI grades against. Mention every required element. If you write "an entity called Books," the AI will pass anything that defines an entity called Books — even if you secretly wanted a `localized` title. Be explicit.
- `###Language` is a syntax-highlighting hint for the rendered code editor. Common values: `cds`, `js`, `ts`, `java`, `abap`, `sql`, `yaml`, `json`, `xml`, `bash`.
- `###Hints` is a bulleted list of nudges shown above the editor and supplied to the grader as context.
- `###AllowFileUpload` (optional, default `false`) opts the step into the :ui[Choose file]{type=tab} tab so learners can upload a UTF-8 text file (`<= 20 KB`) instead of pasting.
- `###Files` (optional) declares up to 5 expected relative file paths (`required` by default, or `(optional)` / trailing `?`). Adding `###Files` automatically enables file upload and renders an expected-files checklist in the widget.
- `###ReferenceSolution` is the canonical answer. Crucially, it is *never shown to the reader directly* — the AI uses it as the grading anchor. On your PR branch you write `###ReferenceSolution` in cleartext; `.github/workflows/tutorial-pr.yml` (or SAGE via `AuthorService.saveRulesVrAnswers`) syncs the secret to `CodeCheckSpecs` in SAP HANA and rewrites the `###ReferenceSolution` body to `@stored-in-ims` before merge, so the solution is neither visible on `main` nor shipped in rendered HTML. If you later edit only `###Goal` or `###Hints`, leave `@stored-in-ims` untouched — the stored reference solution in SAP HANA is preserved automatically.

When a tutorial teaches a specialized domain (for example, exported workflow JSON or clean-core ABAP conventions), you can also add at most one tutorial-wide `[GRADING_CONTEXT]` block in `rules.vr` with `###Domain`, `###GradingCriteria`, and `###CommonMistakes` to guide every AI-graded check in the tutorial (keep literal reference code inside `###ReferenceSolution`, never in `[GRADING_CONTEXT]`). See :tutorial[use-assertions-and-challenges] for `[GRADING_CONTEXT]`, `[ASSERT_N]`, and challenge specs.

### A worked example {time=3m}

Suppose you want to teach tutorial frontmatter. Step 5 of your tutorial walks the reader through three fields: `parser: v2`, `auto_validation: true`, and a numeric `time`. You want to validate that they actually got all three.

On your PR branch in `tutorials/<slug>/rules.vr`, you'd write:

```text
[CODECHECK_5]
###Goal
Write a YAML frontmatter block (between two --- fences) for a tutorial that sets parser to v2, sets auto_validation to true, and sets time to an integer number of minutes. All three fields must be present.

###Language
yaml

###Hints
- Frontmatter is delimited by --- fences at the very top of the file.
- All three fields are top-level YAML keys, not nested.
- The time field is an integer (no quotes, no units).

###ReferenceSolution
---
parser: v2
auto_validation: true
time: 15
---
```

Notice three authoring choices: the goal mentions all three required fields explicitly (otherwise the AI might pass a two-field answer); hints are ordered easy-to-specific so a reader who's almost there only needs the first hint; and the reference solution is just YAML — no commentary, no extra fields the goal didn't request (`tutorial-pr.yml` syncs that YAML to SAP HANA and replaces it with `@stored-in-ims` on the PR branch). The AI compares the reader's answer to *the goal*, not the literal reference. The reference is the floor for grading, not the ceiling.

### Try it yourself (paste code or upload a file) {time=3m}

Below this paragraph you'll see the live `[CODECHECK_4]` widget with `###AllowFileUpload` enabled (:ui[Paste code]{type=tab} and :ui[Choose file]{type=tab} tabs). Write — or save into a local `schema.cds` file and upload via :ui[Choose file]{type=tab} — a small CDS entity definition called `Books` that uses the `: managed` aspect, has a key field `ID : Integer`, and a localized string `title` field with a length annotation:

```cds
entity Books : managed {
  key ID : Integer;
  title  : localized String(111);
}
```

Submit it via :ui[Paste code]{type=tab} or :ui[Choose file]{type=tab}; when you upload a file, you can preview the file contents before clicking :ui[Check my code]{type=button}, and the platform scans the bytes with SAP BTP Malware Scanning before AI grading.

The co-located `tutorials/use-codecheck-to-ai-grade-reader-code/rules.vr` file in this repository carries `[CODECHECK_4]` with `###AllowFileUpload` set to `true` and `###ReferenceSolution` stored in SAP HANA as `@stored-in-ims`. When a `[CODECHECK_N]` block omits `###AllowFileUpload` and `###Files`, the step stays strictly paste-only.

### Enabling code-check on your tutorial {time=3m}

Open a pull request with your `<slug>.md` and `rules.vr` changes to test the widget on `/tutorials-qa/<slug>` before squash-merging to production (see :tutorial[authoring-publish-tutorial]). Two runtime conditions have to be true for `[CODECHECK_N]` to grade reader submissions:

1. **`ChatSettings.codeCheckEnabled` must be `true`** in the platform's HANA chat-settings row. An admin flips this from `/admin-ui/#operations-display` (the *Joule Chat Settings* tile). When off, the directive is silently inert.
2. **Rate limits apply.** A reader can submit 5 attempts per step per 5 minutes, and 30 attempts per hour across all steps. These are per-user, IP-anchored. Most readers never hit the cap; the limits exist to protect against accidental tight-loop submissions.

Code-check shines for short, convergent snippets or small configuration/model files — define an entity, write a function signature, finish a YAML or JSON config. For "explain in your own words" prompts where there's no canonical code answer, see :tutorial[use-validate-to-ai-grade-free-text-answers]. For build-time auto-generation of quiz questions, see :tutorial[use-autoauthor-to-generate-quiz-questions]. For executable CLI/HTTP/file step assertions (`[ASSERT_N]`) and interactive challenges, see :tutorial[use-assertions-and-challenges].

For the admin-side toggle workflow and rate-limit operations, see the [Center Admin docs](https://github.com/sap-tutorials/tutorials-ims/blob/main/docs/authors/center-admin.md).
