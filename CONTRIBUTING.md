# Developing plugins

Use OpenAI's **Plugin Creator** for plugin authoring and **Plugin Eval** for eval configuration and execution. Develop in Codex; skills and references can be drafted with ChatGPT Web and brought into the source here.

## Scaffold a new plugin

1. Agree on the plugin's purpose, skill responsibilities, and any supporting resources. Keep category choices specific to the plugin being designed.
2. Select the official Plugin Creator skill and request a local source scaffold under `plugins/<plugin-name>/` in this marketplace. Follow its local authoring workflow. Request the portable manifest and any compatibility manifest required by the current tooling; no custom generator is needed.
3. Include the initial skills and supporting-file placeholders. Keep missing reference material visibly pending rather than inventing examples or treating a template as content.
4. Register the plugin in `.agents/plugins/marketplace.json`. Add its README link, short description, and development status to the root README.
5. Use Plugin Eval's `init-benchmark` to create its native `.plugin-eval/benchmark.json`, then replace generic starter scenarios with a minimal set that checks the scaffolded skills. Start with one or two scenarios; add coverage as the plugin develops. Use the generated format, not a separate runner or eval schema.
6. Check manifests, skill metadata, links, marketplace paths, and the eval configuration. Use Plugin Eval's static analysis where applicable. Confirm the configured model is supported by the current Codex account before running benchmarks.
7. Run the scaffold scenarios through Codex using Plugin Eval. Review the captured responses against their success checklists, fix failures, and rerun affected scenarios. Do this before requesting review, without waiting for a separate eval instruction.
8. Present the validated scaffold and results for review, including any unresolved limitations. If eval execution is blocked, report the blocker and do not claim it passed. Commit after the user approves; installation and publication are separate actions.

A scaffold is a reviewable starting point, not a claim that its full workflows or host installation have been tested.

## Develop and evaluate

After scaffold review, add the real instructions, reference material, and fixtures. Run the relevant existing native Plugin Eval scenarios through Codex before presenting plugin changes for review, inspect the captured responses, and expand the scenarios around the actual workflows. Documentation-only changes that do not affect behavior or eval configuration need documentation validation rather than another model run. Preserve existing configs rather than reinitializing them on each run.

For conversational scenarios, review the `successChecklist` against the captured responses. Plugin Eval 0.1.2 does not automatically grade those checklists. Distinguish static checks, completed model runs, reviewed expectations, and verified installation when reporting results. Codex behavior is this project's working proxy for ChatGPT Web behavior.

The repo marketplace distributes plugin source. Adding a catalog entry makes a plugin discoverable; install it through the host's Plugins settings to check that installation works. Source changes alone do not prove that an installed cached copy has refreshed.

## Documentation

- Root `README.md`: marketplace overview, plugin listings, and installation entry point.
- `AGENTS.md`: repository rules for coding agents.
- This guide: the reusable creation, review, and evaluation workflow.
- Each plugin's `README.md`: purpose, setup, use, and current verification status.
- Each plugin's `ARCHITECTURE.md`: its design and extension points.
- Each plugin's `EVALUATION.md`: its native scenarios, execution instructions, and result interpretation.

Generated run artifacts stay out of Git. Keep the authored benchmark configuration in Git. Standalone archives, when needed, contain only the selected plugin's runtime files and supporting resources.
