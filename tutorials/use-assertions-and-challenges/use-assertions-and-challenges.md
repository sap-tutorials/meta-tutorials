---
parser: v2
auto_validation: true
primary_tag: tutorial>tutorial
tags:
  - tutorial>intermediate
  - tutorial>tutorial
  - technology-platform>sap-business-technology-platform
  - artificial-intelligence
time: 15
author_name: Thomas Jung
author_profile: https://github.com/jung-thomas
testedWith:
  "@sap/cds": "10.x"
  node: "22"
---

# Add Executable Step Assertions ([ASSERT_N]) and Interactive Challenges ([CHALLENGE_*])
<!-- description --> Author machine-executable [ASSERT_N] rules that compile into downloadable verify.sh agent skills alongside [GRADING_CONTEXT] and opt-in json-render [CHALLENGE_*] widgets in rules.vr.

## You will learn
- How a single `tutorials/<slug>/rules.vr` file serves both AI coding agents (`/tutorials/<slug>/skill` + `verify.sh`) and interactive human learners (`[CHALLENGE_*]`)
- How to write `file`, `cmd`, and `http` executable step assertions (`[ASSERT_N]`) and test `verify.sh` locally
- How to anchor AI grading across free-text questions, code checks, and challenges with `[GRADING_CONTEXT]` without leaking answers
- How to opt steps into guardrailed `json-render` Challenge Widgets using `[CHALLENGE_CAPSTONE]`, `[CHALLENGE_N]`, and `:mcq` / `:text` suffixes

## Prerequisites
- Familiarity with `rules.vr` basics (:tutorial[authoring-validation-rules])
- Optional: SAGE VS Code extension installed for local `verify.sh` testing and visual Challenge Studio (:tutorial[sage-getting-started])

---

### Understand How rules.vr Serves AI Agents and Human Learners {time=2m}

Modern SAP Developer Tutorials are consumed in two ways: human developers reading and practicing in the browser on `developers.sap.com`, and AI coding agents (or CLI-driven learners) executing tutorials as installable skills in a local project workspace.

Instead of maintaining separate test harnesses and quiz files, you declare both verification layers inside `tutorials/<slug>/rules.vr` (with `auto_validation: true` in `<slug>.md` frontmatter):

::diagram[00-skill-and-challenge-flow.svg]{alt="Architecture flow showing tutorials/<slug>/rules.vr feeding [ASSERT_N] into the /tutorials/<slug>/skill zip bundle with SKILL.md and verify.sh for AI agents, and feeding [CHALLENGE_CAPSTONE], [CHALLENGE_N], and [GRADING_CONTEXT] into the json-render Challenge Widget for human learners" caption="One rules.vr file compiles [ASSERT_N] into verify.sh for agentic verification and synthesizes [CHALLENGE_*] widgets for browser learners" src-dark="00-skill-and-challenge-flow-dark.svg"}

1. **Executable Agentic Verification (`[ASSERT_N]`):** When an agent or developer downloads `https://developers.sap.com/tutorials/<slug>/skill`, the platform packages `<slug>-skill.zip` containing `<slug>/SKILL.md` (with provenance metadata) and an executable `<slug>/verify.sh` script compiled directly from your `[ASSERT_N]` blocks.
2. **Interactive Browser Challenges (`[CHALLENGE_*]` + `[GRADING_CONTEXT]`):** When you opt in via `[CHALLENGE_CAPSTONE]` or `[CHALLENGE_N]`, the build pipeline synthesizes guardrailed `json-render` Challenge Widgets (`heading`, `prose`, 4-option `mcq`, and AI-graded `freeText` nodes) while keeping reference answers strictly server-side in SAP HANA.

### Author file, cmd, and http Step Assertions ([ASSERT_N]) {time=4m}

In `[ASSERT_N]`, `N` is the **1-based step number** matching the `###` step headings in `<slug>.md`. A single step can define multiple `[ASSERT_N]` blocks, which run in order inside `verify.sh`.

| Section | `file` Assertion | `cmd` Assertion | `http` Assertion | Purpose & Accepted Format |
|---|---|---|---|---|
| `###Type` | **Required** (`file`) | **Required** (`cmd`) | **Required** (`http`) | Selects the assertion runner in `verify.sh` |
| `###Path` | **Required** (relative file path) | Not used | **Required** (URL path, e.g. `/odata/v4/catalog/Books`) | Target file on disk or HTTP path appended to `$BASE_URL` |
| `###Run` | Not used | **Required** (shell command) | Not used | Command executed via subshell (`out=$(... 2>&1)`) |
| `###Method` | Not used | Not used | **Required** (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`) | HTTP request verb passed to `curl -X` |
| `###Expect` | **Required** (`exists` or `contains`) | **Required** (`exit <int>`, e.g. `exit 0`) | **Required** (`status <int>`, e.g. `status 200`) | Primary pass condition (`contains` requires `###Match`) |
| `###Match` | **Required** for `contains` (omit for `exists`) | Optional | Optional | POSIX Extended Regular Expression (`grep -Eq`) matched against file content, command output, or HTTP response body |
{.sortable .filterable}

Walk through a complete `rules.vr` snippet for a SAP Cloud Application Programming Model (CAP) tutorial using all three assertion types:

:::walkthrough
```text
[ASSERT_2]
###Type
file
###Path
db/schema.cds
###Expect
contains
###Match
entity\s+Books

[ASSERT_3]
###Type
cmd
###Run
npx cds compile db/schema.cds
###Expect
exit 0
###Match
Books

[ASSERT_4]
###Type
http
###Method
GET
###Path
/odata/v4/catalog/Books
###Expect
status 200
###Match
"value"\s*:
```
1. {1-9} Step 2 `file` check: verifies `db/schema.cds` exists in the learner's workspace and matches the POSIX ERE `entity\s+Books`.
2. {11-19} Step 3 `cmd` check: runs `npx cds compile db/schema.cds`, requires exit code `0`, and confirms stdout/stderr matches `Books`.
3. {21-31} Step 4 `http` check: sends `GET ${BASE_URL}/odata/v4/catalog/Books` (defaulting `BASE_URL` to `http://localhost:4004`), checks for HTTP `200`, and matches `"value"\s*:` in the JSON payload.
:::

To test your assertions locally before opening a Pull Request:

- **Inside SAGE:** Open Validation Rules Studio (:ui[Validation Rules (rules.vr)]{type=button} at line 1) and click :ui[▶ Test Assertions (verify.sh)]{type=button}, or ask Copilot Chat to run `#sage_generate_verify_script`.
- **From any terminal (published tutorial skill bundle):**

```console
$ curl -fsSLO https://developers.sap.com/tutorials/use-assertions-and-challenges/skill
$ unzip -q skill -d .skill-check && bash .skill-check/use-assertions-and-challenges/verify.sh
Running check for file @ step 2.0
  PASS: step 2 assert 0 (file)
All checks passed.
```

> [!TIP]
> When your tutorial includes `http` assertions against a custom local port or deployed Cloud Foundry route, override `BASE_URL` at runtime: `BASE_URL=http://localhost:8080 bash verify.sh`.

### Anchor AI Grading with [GRADING_CONTEXT] {time=3m}

Add **at most one** top-level `[GRADING_CONTEXT]` block per `rules.vr` to give domain-specific rubric instructions to SAP AI Core across every AI-graded free-text question (`###Grading: ai-judged`), `[CODECHECK_N]`, and `json-render` Challenge Widget in your tutorial:

```text
[GRADING_CONTEXT]
###Domain
This tutorial teaches SAP Cloud Application Programming Model (CAP 10) domain modeling
and OData V4 service exposure in Node.js 22.
###GradingCriteria
Accept answers and CDS definitions that use valid CQL/CDS syntax, @readonly projections,
and @requires: 'authenticated-user' on the service or entity. Variable aliases (e.g. `my`
vs `db`) are flexible as long as the namespace import matches.
###CommonMistakes
Learners frequently confuse SQL SELECT strings with cds.ql tagged templates, omit the
key keyword on entity identifiers, or place service annotations below the entity block.
```

The parser assembles `###Domain`, `###GradingCriteria`, and `###CommonMistakes` in fixed order (skipping any empty subsection) and passes them to the server-side AI grader alongside the step's rubric.

> [!WARNING]
> **Anti-leak security rule:** `[GRADING_CONTEXT]` is **rubric guidance only — never place literal reference answers or secret solutions inside `[GRADING_CONTEXT]`**. Unlike `###Match` and `###ReferenceSolution` (which live server-side in SAP HANA, are replaced by `@stored-in-ims` on `main`, and pass through `redactReferenceLeaks`), `[GRADING_CONTEXT]` remains readable in your repository's `rules.vr` file and is not redacted as an answer key.

### Opt In to json-render Challenge Widgets ([CHALLENGE_*]) {time=4m}

Interactive `json-render` Challenge Widgets are **strictly opt-in**: zero challenge widgets are generated unless `rules.vr` includes an explicit `[CHALLENGE_*]` directive.

Choose the scope and optional question-type suffix (`:mcq` for 4-option multiple choice only, `:text` for AI-graded free-text only, or omit the suffix for combined `mcq` + `freeText`):

```text
# Recommended cost-effective default — targets ONLY the final substantive step
# that lacks a hand-authored [VALIDATE_N] (falling back to the last substantive step):
[CHALLENGE_CAPSTONE]
[CHALLENGE_CAPSTONE:text]

# Target a specific 1-based step number N (overrides global scope on step N):
[CHALLENGE_3]
[CHALLENGE_4:mcq]

# Opt in every substantive step that does not already have a hand-authored [VALIDATE_N]:
[CHALLENGE_ALL]
[CHALLENGE_ALL:mcq]
```

Why **start with `[CHALLENGE_CAPSTONE]`**?
- It places a rich synthesis challenge at the end of the tutorial where learners bring concepts together, without multiplying build-time AI synthesis tokens across simple setup steps.
- Any step that already has a hand-authored `[VALIDATE_N]` quiz keeps your hand-authored quiz untouched when using `[CHALLENGE_CAPSTONE]` or `[CHALLENGE_ALL]`.

> [!TIP]
> In the **SAGE VS Code extension**, you can toggle `[CHALLENGE_CAPSTONE]` in **Validation Rules Studio**, or click :ui[$(extensions) + Challenge Widget]{type=button} above any `###` step heading to visually compose `heading`, `prose`, 4-option `mcq`, and AI-graded `freeText` nodes with live preview and automatic server-side answer separation.

### Run Pre-PR Quality Checks and Explore Related Guides {time=2m}

Use this interactive checklist before opening your Pull Request:

- [ ] Confirm `auto_validation: true` is set in `tutorials/<slug>/<slug>.md` frontmatter
- [ ] Verify every `[ASSERT_N]`, `[VALIDATE_N]`, and `[CHALLENGE_N]` step number `N` matches the 1-based `###` step headings in `<slug>.md`
- [ ] Check `[ASSERT_N]` syntax: `file` uses `exists` or `contains` (with `###Match`), `cmd` uses `exit <int>`, and `http` uses `status <int>`
- [ ] Confirm `[GRADING_CONTEXT]` contains rubric guidance only and zero literal reference answers
- [ ] On your PR branch, mark `[x]` or write cleartext `###Match` answers normally (never type the HANA sentinel manually; `.github/workflows/tutorial-pr.yml` or SAGE syncs secrets to HANA automatically)
- [ ] Run :ui[▶ Test Assertions (verify.sh)]{type=button} in SAGE or test `bash verify.sh` locally

Continue mastering SAP tutorial validation and AI grading with these companion tutorials:
- :tutorial[authoring-validation-rules] — end-to-end reference for Single-Repo `rules.vr` quizzes and `@stored-in-ims` secret storage
- :tutorial[use-codecheck-to-ai-grade-reader-code] — grade learner-submitted source code and optional file uploads with `[CODECHECK_N]`
- :tutorial[use-validate-to-ai-grade-free-text-answers] — author open-ended `###Grading: ai-judged` free-text questions
- :tutorial[use-autoauthor-to-generate-quiz-questions] — synthesize step and YouTube transcript quizzes at build time with `[AUTOAUTHOR_*]`
