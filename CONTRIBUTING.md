# Developing plugins

Use OpenAI's **Plugin Creator** for plugin authoring and **Plugin Eval** for eval configuration and execution. Develop in Codex; skills and references can be drafted with ChatGPT Web and brought into the source here.

## Change workflow

1. Agree on the scope and start a focused `codex/<change-name>` branch from up-to-date `main`. Keep unrelated changes in separate PRs.
2. Implement the change and update its documentation and existing evals as needed.
3. Give a native general-purpose subagent a scoped verification task, and give the native reviewer the independent diff review. Supply the scope and base/head revisions to both. For a working-tree review, explicitly include uncommitted and new files. They can work in parallel while the main agent keeps the diff stable.
4. Wait for both reports, share verification results with the reviewer, and address actionable findings. Rerun affected checks and request a focused re-review after fixes. Report blockers rather than calling blocked checks or reviews complete.
5. Commit and push the branch, then open or update a **draft PR** against `main`. Branch commits, pushes, and draft PR creation are part of preparing the change for review; they do not require a separate approval. Make sure the final commit is covered by verification and review.
6. Give the user the PR link, relevant diff, verification results, review findings, and any remaining limitations. Merge only after explicit user approval. Installation and publication require their own authorization.

A reviewer subagent's report is not a GitHub approving review.

## Subagent responsibilities

| Agent | Responsibility | Output |
| --- | --- | --- |
| General-purpose subagent, assigned verification | Run relevant checks using official tooling and assess captured eval responses against their checklists. | Checks performed, evidence, passed/failed expectations, blockers, and coverage gaps. |
| Native reviewer | Independently inspect the diff for correctness, regressions, scope, conflicting instructions, and missing coverage. | Prioritized findings with file/line references and suggested fixes, or no actionable findings with limitations. |

Use Codex's existing general-purpose subagent and native reviewer. The verification task should specify relevant checks and require evidence-based assessment of captured eval responses. Neither should edit implementation files, commit, push, open PRs, merge, or delegate further. The main agent owns fixes and PR preparation; verification may produce generated reports and ignored eval artifacts.

Do not add custom agent definitions or an agent framework. Use the native reviewer exposed by the client; `codex review` is the CLI review entry point. If a required native capability is unavailable, report the blocker rather than silently replacing independent review with self-review.

## Scaffold a new plugin

On the change branch:

1. Agree on the plugin's purpose, skill responsibilities, and supporting resources. Keep category choices specific to that plugin.
2. Select official Plugin Creator and request a local source scaffold under `plugins/<plugin-name>/` in this marketplace. Follow its local authoring workflow. Request the portable manifest and any compatibility manifest required by the current tooling.
3. Include the initial skills and supporting-file placeholders. Keep missing references visibly pending rather than inventing examples or treating a template as content.
4. Register the plugin in `.agents/plugins/marketplace.json`. Add its README link, description, category, and development status to the root README.
5. Use Plugin Eval's `init-benchmark` to generate `.plugin-eval/benchmark.json`. Replace generic starter scenarios with one or two basic checks for the scaffolded skills; expand coverage as the plugin develops. Do not create a custom runner or eval schema.
6. Complete the verifier/reviewer handoff and draft PR workflow above before presenting the scaffold for review.

A scaffold is a reviewable starting point, not a claim that its full workflows or installation have been tested. Once the scaffold is approved and merged, develop substantive content in subsequent focused PRs.

## Develop and evaluate

The verifier checks relevant manifests, skill metadata, links, marketplace paths, and eval configuration, and uses Plugin Eval's static analysis where applicable. Before live benchmarks, confirm the configured model is supported by the current Codex account. Do not silently substitute a model or replace an existing config.

For plugin behavior or executable eval configuration changes, run the relevant existing Plugin Eval scenarios through Codex. Read the captured responses and assess every `successChecklist` expectation; Plugin Eval 0.1.2 does not automatically grade those checklists. Fix failures and rerun affected scenarios. Use the official tooling rather than adding custom eval infrastructure.

Documentation-only changes that do not affect behavior or eval configuration need documentation validation rather than another model benchmark. Be clear about what was exercised versus only inspected.

Distinguish static checks, completed model runs, reviewed expectations, and verified installation in reports. Codex behavior is this project's working proxy for ChatGPT Web behavior, not actual Web testing.

Track Plugin Eval's reliability and performance using its existing reports and run artifacts. When an issue appears, record the tool/model versions, scenario, observed behavior, and reproduction steps in a repository issue or PR. Distinguish tool overhead from model usage and task complexity. If a tool change is warranted, aim for a focused, tested fix and a PR to OpenAI's upstream repository rather than maintaining a private workaround. Do not add a separate tracking or eval framework.

The repo marketplace distributes plugin source. Adding a catalog entry makes a plugin discoverable; install through the host's Plugins settings to check installation when authorized. Source changes alone do not prove an installed cached copy has refreshed.

## Documentation and artifacts

- Root `README.md`: marketplace overview, plugin listings, and installation entry point.
- `AGENTS.md`: rules for coding agents, including required delegation and PR handoff.
- This guide: the reusable development, verification, review, and PR workflow.
- Each plugin's `README.md`: purpose, setup, use, and verification status.
- Each plugin's `ARCHITECTURE.md`: design and extension points.
- Each plugin's `EVALUATION.md`: scenarios, execution instructions, and result interpretation.

Keep authored benchmark configuration in Git and generated run artifacts out of Git. When needed, standalone archives contain only the selected plugin's runtime files and supporting resources. The PR template belongs to this repository's development workflow, not an installable plugin.
