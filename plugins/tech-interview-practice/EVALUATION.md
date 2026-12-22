# Evaluation

Use OpenAI's **Plugin Eval** in Codex to run the checks in [`.plugin-eval/benchmark.json`](.plugin-eval/benchmark.json).

## Current checks

| Skill | Expected behavior |
| --- | --- |
| `tech-interview-practice` | Offer basic data structures as the available category without presenting planned categories as implemented. |
| `basic-data-structures` | Load its empty reference catalog and request examples instead of inventing a question. |

These check the scaffold, not a full interview. Expand coverage as reference questions and interview instructions are added.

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

- Both checks completed with `gpt-6.1-sol` and passed response review.
- Manifests, skill metadata, links, marketplace entries, and scenario paths were checked locally.
- Marketplace installation and full interview behavior remain unverified.

Publisher name and website are included in both manifests. Plugin Eval 0.1.2 still flags the omitted privacy-policy and terms URLs, although those URLs are optional for skills-only ZIP submissions under the [current OpenAI requirements](https://developers.openai.com/plugins/deploy/submission-errors#listing-and-interface-errors). These static findings are separate from the two behavior checks above.
