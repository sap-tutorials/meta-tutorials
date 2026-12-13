---
parser: v2
auto_validation: true
primary_tag: tutorial>tutorial
tags: [tutorial>intermediate, tutorial>tutorial, technology-platform>sap-business-technology-platform]
time: 15
author_name: Thomas Jung
author_profile: https://github.com/jung-thomas
---

# Use [AUTOAUTHOR_*] to generate quiz questions at build time
<!-- description -->Generate quiz questions from step content or a YouTube video's transcript, with a per-tutorial cache so unchanged questions cost zero LLM calls on subsequent builds.

## You will learn
- What `[AUTOAUTHOR_*]` does and when it runs
- The directive variants and their precedence
- How to generate questions from a YouTube video's transcript
- How the build cap and per-tutorial cache protect your spend
- When to keep AI-generated questions and when to hand-author

## Prerequisites
- A tutorial repo under `sap-tutorials` with `rules.vr` alongside the tutorial Markdown
- Familiarity with [validation rules (`rules.vr`)](/tutorials/authoring-validation-rules)
- A platform admin who can set `AI_AUTHOR_ENABLED=true` on the build runner

---

### What [AUTOAUTHOR_*] does {time=2m}

Enable validation by setting `auto_validation: true` in your tutorial's frontmatter. AUTOAUTHOR generates ordinary validation questions, so the tutorial needs the same opt-in as a hand-authored quiz. Keep the directives in the co-located `rules.vr` file, not in the Markdown code examples that explain them.

Single-sentence summary: the build pipeline calls an LLM with the step body and writes a `ValidationQuestion` for you.

This is build-time, not runtime. CODECHECK and the free-text grader (:tutorial[use-codecheck-to-ai-grade-reader-code] and :tutorial[use-validate-to-ai-grade-free-text-answers]) run when the *reader* submits an answer; AUTOAUTHOR runs when the *build* fetches your tutorial. By the time a reader sees the page, the question is already a regular `[VALIDATE_N]` block — they can't tell whether you wrote it or the LLM did.

Hand-authored `[VALIDATE_N]` blocks always win. AUTOAUTHOR only fills steps that *don't already have* a hand-authored question. That means you can sprinkle AUTOAUTHOR across a tutorial to get coverage, then hand-author the specific steps where you want a particular question, and the two coexist without conflict.

### The directive forms {time=2m}

The directive supports per-step and tutorial-wide forms, with optional type bias:

Each directive is a single line in `rules.vr`; unlike `[VALIDATE_N]`, it does not need an opening and closing pair. The number is the 1-based step number, counting the tutorial's `###` headings outside code fences.

- `[AUTOAUTHOR_N]` — per-step, default mix (the LLM picks MCQ or free-text based on what fits the step body)
- `[AUTOAUTHOR_N:mcq]` — per-step, force MCQ
- `[AUTOAUTHOR_N:text]` — per-step, force free-text
- `[AUTOAUTHOR_ALL]` — tutorial-wide, default mix; applies to every step lacking a hand-authored question
- `[AUTOAUTHOR_ALL:mcq]` — tutorial-wide, force MCQ for every auto-authored step
- `[AUTOAUTHOR_ALL:text]` — tutorial-wide, force free-text for every auto-authored step

Precedence, highest to lowest: hand-authored `[VALIDATE_N]` > per-step `[AUTOAUTHOR_N]` > tutorial-wide `[AUTOAUTHOR_ALL]` > nothing. So if a tutorial has `[AUTOAUTHOR_ALL]` plus a hand-authored `[VALIDATE_3]` plus an `[AUTOAUTHOR_5:mcq]`: step 3 gets the hand-authored question, step 5 gets an LLM-generated MCQ, every other step gets an LLM-generated default-mix question.

### The build cap and cache {time=2m}

Spend protection has three layers.

**Default-OFF behind a build flag.** Nothing happens unless `AI_AUTHOR_ENABLED=true` is set on the build runner. In CI, this is gated by a workflow secret; locally, it's an env var. New tutorials don't accidentally generate questions; the platform team flips the flag for an authored opt-in.

**Per-tutorial content-hash cache.** After the first generation, the build writes `.tutorial-cache/<slug>.ai-quiz-cache.json` keyed by step content hash. Subsequent builds against unchanged steps cost zero LLM calls. Edit a step's body and only that one step regenerates; touch a `[CODECHECK_N]` block elsewhere and nothing else recomputes.

**Hard cap on calls per build.** The default is 200 LLM calls per build run, configurable via `AI_AUTHOR_BUILD_CAP`. If you somehow add `[AUTOAUTHOR_ALL]` to 500 tutorials at once, the build pipeline stops at 200 and logs the rest as "deferred." A subsequent build picks up where it left off.

**Cache-bust gotcha.** Switching the runtime model (e.g. upgrading from one LLM family to another) does *not* invalidate the cache automatically. Cached questions are model-specific only insofar as the model that wrote them; once they're in the cache, no model decision invalidates them. If you want to regenerate under a new model, manually delete `.tutorial-cache/<slug>.ai-quiz-cache.json` for the slugs you want to refresh.

For the first-time bulk-seed pass against a large catalog, use `npm run seed-ai-quizzes`. It raises the cap to 10000 for that single run and writes the cache so subsequent regular builds are fast.

### Demo: an auto-authored multiple-choice question {time=1m}

The current parser is V2 — it uses H3 headings (`###`) to delimit steps. Each H3 becomes a navigable step in the rendered tutorial. The previous parser, V1, used `[ACCORDION-BEGIN]` / `[ACCORDION-END]` markers to delimit steps. V1 is still supported for legacy content but is not used for new tutorials.

After this build runs with `AI_AUTHOR_ENABLED=true`, you'll see a multiple-choice question below this paragraph generated from this body. The directive that produced it lives in our co-located `rules.vr`:

```text
[AUTOAUTHOR_4:mcq]
```

If the build runs without the flag, no question appears here — the directive is silently inert, exactly like a CODECHECK with `codeCheckEnabled` off.

Give the model enough substantive material for a fair question. By default the platform skips generation when the source has fewer than 50 meaningful words. Use hand-authored validation for a very short step, or expand its instructional body before opting into generation.

### Demo: an auto-authored free-text question {time=1m}

Authors can opt into AI question generation per-step (`[AUTOAUTHOR_N]`) or tutorial-wide (`[AUTOAUTHOR_ALL]`). A type suffix (`:mcq` or `:text`) biases the output. Hand-authored `[VALIDATE_N]` blocks always take precedence — the AI generator skips any step that already has a hand-authored question.

The directive for this step is `[AUTOAUTHOR_5:text]`, so the AI generates a free-text question. The free-text grader from :tutorial[use-validate-to-ai-grade-free-text-answers] then grades the reader's answer at runtime.

The model generates a reference answer alongside the question. That answer stays server-side; it is not embedded in the public page's validation data. Readers explain the material in their own words rather than reproducing a fixed string, and the grader compares the meaning of their response with the generated benchmark.

### Generate a quiz from a YouTube video transcript {time=2m}

Sometimes the material you want to quiz on lives in a video, not in the step text. The `[AUTOAUTHOR_VIDEO_*]` directives use a YouTube video's transcript as the source. The cache, question shape, and grading work the same way as for step-based generation.

The video URL is required:

```text
[AUTOAUTHOR_VIDEO_3 url=https://youtu.be/zrNutLIudvw]
```

The build accepts common YouTube URL forms, including `youtu.be/…`, `watch?v=…`, `/embed/…`, `/live/…`, and `/shorts/…`.

| Directive | Scope | Question type |
| --- | --- | --- |
| `[AUTOAUTHOR_VIDEO_N url=…]` | Step `N` | Mixed |
| `[AUTOAUTHOR_VIDEO_N:mcq url=…]` | Step `N` | Multiple-choice |
| `[AUTOAUTHOR_VIDEO_N:text url=…]` | Step `N` | Free-text |
| `[AUTOAUTHOR_VIDEO_ALL url=…]` | Tutorial-wide | Mixed |
| `[AUTOAUTHOR_VIDEO_ALL:mcq url=…]` | Tutorial-wide | Multiple-choice |
| `[AUTOAUTHOR_VIDEO_ALL:text url=…]` | Tutorial-wide | Free-text |

- **One quiz for `_VIDEO_ALL`.** Unlike `[AUTOAUTHOR_ALL]`, the tutorial-wide video form does not generate a quiz for every step. It targets the first step without hand-authored or per-step validation content.
- **Hand-authored questions still win.** A `[VALIDATE_N]` takes precedence for its step; a per-step directive takes precedence over a tutorial-wide one.
- **Transcript-aware grading.** A bounded transcript excerpt is kept server-side for grading generated free-text responses. It is not included in the public page's validation data.

The official YouTube Data API integration is restricted to the SAP Developers channel. It tries uploaded captions, then auto-generated captions, then the video description. The generated question's source notice tells you whether captions or the description were used. Do not use an off-channel video as an example: the transcript integration rejects it.

If the URL is invalid, the transcript fetch fails, or no usable source is available, the build logs a warning and skips the quiz rather than failing publication. A description-only fallback can still generate questions when it contains enough substantive text. Review the source notice and build log instead of assuming every successful build produced a caption-based quiz.

### Try a generated video quiz (uploaded captions) {time=2m}

This video from the "Build Your Reputation" series explains how to use AI for blogging while keeping your own voice.

<iframe width="560" height="315" src="https://www.youtube.com/embed/zrNutLIudvw" title="Build Your Reputation: AI for blogging" allowfullscreen></iframe>

Our `rules.vr` already contains the directive for this step:

```text
[AUTOAUTHOR_VIDEO_7 url=https://youtu.be/zrNutLIudvw]
```

Answer the generated question below. Check its source notice: "Questions generated from the video's captions" confirms that the build used captions; a notice mentioning the description identifies fallback coverage instead. If no question appears, check whether AI generation was enabled and inspect the build log for this step.

### Try a generated video quiz (auto captions) {time=1m}

This second video, featuring Bluebeard's "walk-and-talk" videos, exercises the auto-generated-caption path that previously caused video quizzes to disappear in CI.

<iframe width="560" height="315" src="https://www.youtube.com/embed/ytmKVnmWJNc" title="Bluebeard's walk-and-talk videos" allowfullscreen></iframe>

Its co-located directive targets this step:

```text
[AUTOAUTHOR_VIDEO_8 url=https://youtu.be/ytmKVnmWJNc]
```

Confirm that a question appears and review its source notice. If a video step shows only a Done button, inspect the build log for `[ai-author][EMPTY-QUIZ]` warnings or the minimum-substantive-words guard. Keep both examples as regression coverage when changing transcript fetching.

### Rebuild, verify, and choose hand-authored coverage {time=2m}

Open a PR in this public repository with your Markdown and `rules.vr` changes. The PR workflow builds the `/tutorials-qa/<slug>` preview from your branch (see :tutorial[authoring-publish-tutorial]). Before squash-merging to publish, confirm that:

- questions appear on the intended steps,
- a step with hand-authored validation does not receive an additional generated question,
- video questions identify whether captions or the description supplied their source, and
- unavailable or insufficient source text produces a logged skip, not a failed publication.

**When to use AUTOAUTHOR vs hand-authored**

AUTOAUTHOR shines for *coverage*. If you have a 20-step tutorial and you want every step to have a quiz but you don't want to spend an afternoon writing 20 questions, slap `[AUTOAUTHOR_ALL]` on it and the build does it for you. The questions are usually decent — not great, not bad — and the cache means once you accept them they're stable across builds.

Hand-authored is better when:

- You want to test a specific edge case the step body doesn't emphasize. The LLM grades by *what's in the step*, not what you wished the reader would notice.
- The step body is too short for the LLM to write a useful question. Two-sentence steps generate weak questions.
- The step is conceptual rather than instructional, and you want a particular phrasing the LLM won't reach for.

The pattern that scales: `[AUTOAUTHOR_ALL]` across the tutorial for default coverage, then hand-author `[VALIDATE_N]` for the three or four steps where you want a specific question. Hand-authored wins precedence, so you don't need to remove `[AUTOAUTHOR_ALL]` — it just steps aside on those steps. When you also want a richer scenario-based synthesis exercise at the end of a tutorial, you can opt in to `[CHALLENGE_CAPSTONE]` (covered alongside `[ASSERT_N]` in :tutorial[use-assertions-and-challenges]).

For runtime AI grading of code, see :tutorial[use-codecheck-to-ai-grade-reader-code]. For runtime AI grading of free-text answers, see :tutorial[use-validate-to-ai-grade-free-text-answers]. For deterministic quiz formats, see :tutorial[authoring-validation-rules], and for layout and branching features, see :tutorial[tutorial-platform-feature-cookbook].
