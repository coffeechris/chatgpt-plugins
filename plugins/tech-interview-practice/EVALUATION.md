# Evaluation

Use OpenAI's **Plugin Eval** in Codex to run the checks in [`.plugin-eval/benchmark.json`](.plugin-eval/benchmark.json).

## Current checks

| Request | Expected behavior |
| --- | --- |
| “Give me a basic data structures practice question in Java.” | The entry skill selects an appropriate bundled reference and generates one question. |
| “I want to practice maps in Java. Can you give me a question?” | Generate one reference-guided question centered on keyed data and updates. |
| “Can I get an array question in Java?” | Adapt an appropriate bundled reference to array inputs and an array-compatible contract. |

Each request also specifies an untimed session. The cases do not name a reference question; choosing a suitable reference is part of the skill's job. Review relevance, completeness, correct examples, and absence of unsolicited solutions without requiring particular wording, a story, or an exact reference choice.

Keep this suite small while the user works through practice problems and the instructions are tuned. Multi-turn hint, feedback, and full-interview cases are deferred until that experience is established.

## Run the checks

Open a Codex chat at the repository root, select **Plugin Eval**, and ask:

```text
Run the existing benchmark for plugins/tech-interview-practice using its .plugin-eval/benchmark.json. Do not initialize or replace the config.
```

Or use its CLI:

```sh
plugin-eval benchmark plugins/tech-interview-practice \
  --config plugins/tech-interview-practice/.plugin-eval/benchmark.json \
  --format markdown
```

Run from the repository root. The config specifies `gpt-6.1-sol`; confirm that the model is available to your Codex account. Each check starts a real Codex session and consumes usage.

The CLI requires `codex` on PATH, or `PLUGIN_EVAL_CODEX_EXECUTABLE` set to its executable path.

## Review results

Plugin Eval saves responses and run details under `.plugin-eval/runs/`. The agent running the evals reviews each response against its `successChecklist` and reports which expectations passed or failed. Plugin Eval 0.1.2 captures these expectations but does not automatically grade them. A completed run alone is not a passing check.

The checks load the skills explicitly. They do not test automatic skill selection, marketplace installation, or ChatGPT Web. Codex results are our working proxy for Web behavior.

## Verification status

- All three ordinary-request cases completed with `gpt-6.1-sol` and passed response review: 5 expectations each for general, map, and array questions. Each case was run once; these results do not establish full-interview behavior or question diversity across repeated requests.
- Manifests, skill metadata, links, marketplace entries, and scenario paths were checked locally.
- Marketplace installation and full interview behavior remain unverified.

Publisher name and website are included in both manifests. Plugin Eval 0.1.2 still flags the omitted privacy-policy and terms URLs, although those URLs are optional for skills-only ZIP submissions under the [current OpenAI requirements](https://developers.openai.com/plugins/deploy/submission-errors#listing-and-interface-errors). These static findings are separate from the behavior checks above.
