# Repository conventions

This repository is a marketplace of independent plugins targeting ChatGPT Web and Codex.

- Use OpenAI's official Plugin Creator skill/tooling to scaffold new plugins. Follow its documented local authoring workflow and `CONTRIBUTING.md` rather than inventing a generator.
- Put each plugin under `plugins/<lowercase-kebab-case-name>/`. Match its root `plugin.json` name to the directory name and version it independently.
- Use the portable Agent Plugins manifest format. Keep skills at `skills/<skill-name>/SKILL.md` within each plugin.
- Bundle all runtime instructions, references, scripts, and assets inside the owning plugin. Do not reference sibling plugins or repository-level files from packaged skills.
- Put related workflow categories in skills within a plugin; put unrelated products in separate plugins.
- Register every plugin in `.agents/plugins/marketplace.json`, using a repository-relative source path and metadata consistent with its manifest. This catalog is the repository's distribution entry point.
- Keep the root README's plugin list current, linking to each plugin's README with a short description and status. Keep the root README focused on marketplace discovery, installation, and the official Plugin Creator entry point.
- Document each plugin's scope, setup, and installation verification status in its own README. Put its design in `ARCHITECTURE.md` and detailed eval instructions in `EVALUATION.md` when needed.
- Target both ChatGPT Web and Codex. Do not impose product restrictions unless requested. Document host-specific dependencies and provide conversational alternatives where practical.
- Distribute plugins through the repository marketplace. When a standalone archive is needed, package and release one plugin at a time. Keep generated archives outside plugin source directories and exclude unrelated repository files.
- Validate JSON and skill YAML, referenced file paths, and the final package inventory when packaging. Do not claim host compatibility has been tested until it has been exercised in that host.
- Develop skills using Codex and include evals for every plugin using OpenAI's plugin-eval tooling. Start with basic checks for scaffolded skills, then expand coverage as workflows and reference material are developed. Do not add custom eval infrastructure. Run evals through Codex and treat those results as the working proxy for ChatGPT Web behavior; do not report them as actual Web tests.
- Before presenting a new scaffold or plugin changes for review, run the relevant existing Plugin Eval scenarios through Codex and inspect the captured responses against their success checklists. Fix failures and rerun affected scenarios. Report what passed and any unresolved limitations; if execution is blocked, state the blocker rather than claiming readiness. Do not require a separate user request to run these evals. For documentation-only changes that do not affect plugin behavior or eval configuration, validate the documentation without repeating model runs.
- Work on a focused `codex/` branch, never directly on `main`. Commit and push branch changes as needed to open or update a draft PR; do not require approval for those review-preparation steps. Merge only after explicit user approval. Installation and publication are separate actions. Preserve the current source and eval config when iterating.
- Include the relevant diff when handing off file changes for review, along with a brief summary and verification results.

## Verification and review handoff

- The main agent implements changes, then delegates verification to a native general-purpose subagent with a scoped verification task and independent diff review to the native reviewer. Use the existing Codex agents; do not create custom agent definitions. Follow `CONTRIBUTING.md` for the full workflow.
- Give each agent the change scope and base/head revisions. Include uncommitted and new files when checking a working tree. They may work in parallel on a stable diff; only the main agent fixes source files. Pass verification results to the reviewer before finalizing the review.
- Wait for both reports. Address actionable findings and rerun affected checks or request a focused re-review after fixes. If an agent or required check cannot run, report the blocker instead of silently substituting a self-review or claiming readiness.
- These delegation instructions apply to the main agent. The verification subagent and native reviewer perform their assigned jobs and return; they must not recursively delegate this workflow.
- Before handing the draft PR to the user, confirm the final commit is covered by verification and review, summarize results and unresolved limitations in the PR, and provide a clickable PR/diff link. Agent review does not count as a GitHub approving review.
