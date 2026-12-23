# Evaluation

Use OpenAI's **Plugin Eval** in Codex to run the checks in [`.plugin-eval/benchmark.json`](.plugin-eval/benchmark.json).

## Current checks

| Request | Expected behavior |
| --- | --- |
| “Give me a basic data structures practice question in Java.” | The entry skill generates one question with basic data structures central to its solution and roughly comparable difficulty. |
| “I want to practice maps in Java. Can you give me a question?” | Generate one question centered on keyed data, not a renamed inventory-command processor. |
| “Can I get an array question in Java?” | Generate one question with arrays central to its solution, not a reskinned allocation task. |

Each request also specifies an untimed session. The cases do not name a reference question. Review category alignment, approximate difficulty, completeness, correct examples, and absence of unsolicited solutions. The problem type and algorithm can differ from the references. Reject superficial reskins of their command-processing and allocation tasks without requiring a particular replacement problem.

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

- All three ordinary-request cases completed with `gpt-6.1-sol` and passed review of all 15 expectations under the revised calibration and novelty criteria. They generated different underlying tasks from the references, with correct examples and no solutions or hints. Each case was sampled once; repeated-question diversity and full interviews remain untested.
- Manifests, skill metadata, links, marketplace entries, and scenario paths were checked locally.
- Marketplace installation and full interview behavior remain unverified.

Publisher name and website are included in both manifests. Plugin Eval 0.1.2 still flags the omitted privacy-policy and terms URLs, although those URLs are optional for skills-only ZIP submissions under the [current OpenAI requirements](https://developers.openai.com/plugins/deploy/submission-errors#listing-and-interface-errors). These static findings are separate from the behavior checks above.
