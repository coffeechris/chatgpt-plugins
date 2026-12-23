# Tech Interview Practice architecture

One plugin contains an entry skill and a skill for each problem category. This keeps category-specific instructions and reference questions together while sharing the interview lifecycle.

## Responsibilities

- `tech-interview-practice` guides category selection and loads the selected category skill, preserving the user's session preferences.
- `basic-data-structures` generates questions and conducts interviews, requested hints, and post-session coaching for arrays, lists, maps, and sets. It can also be invoked directly.
- Each category has its own set of reference questions bundled with the plugin. Its skill uses those examples to calibrate category alignment and approximate difficulty, not to restrict generation to their algorithms. The collection need not cover every allowed problem type. Reference questions are not shared across categories. Permanent additions and edits go through repository pull requests. Examples supplied in a conversation are temporary session inputs and do not update the bundled questions.
- `references/interview-protocol.md` defines the shared interview lifecycle, hint progression, and debrief.

## Layout

```text
plugin.json
.codex-plugin/plugin.json
.plugin-eval/benchmark.json
references/interview-protocol.md
skills/
  tech-interview-practice/SKILL.md
  basic-data-structures/
    SKILL.md
    references/
      questions.md
      map-inventory-command-processor.md
      list-order-fulfillment.md
```

`plugin.json` is the portable manifest. The synchronized `.codex-plugin/plugin.json` compatibility manifest lets Plugin Eval 0.1.2 recognize this directory as a plugin. Keep both manifests' identity, version, and presentation aligned.

`.plugin-eval/benchmark.json` contains development scenarios, not interview reference questions. Generated run artifacts are ignored by Git. Exclude `.plugin-eval/` from standalone installation archives.

## Development stages

The entry skill, category skill, and shared protocol are in place. Basic data structures now has two bundled references: one for map-based command processing and one for coordinated list traversal. Both remain examples within the same category skill.

Use the native Plugin Eval checks to inspect generated question quality, then refine the references and interview instructions through practice. Full interview sessions and later categories remain future work. Difficulty instructions can be added later if needed.

## Add a category

1. Add a skill under `skills/<category-name>/` that defines the category's scope and follows the shared [interview protocol](references/interview-protocol.md).
2. Bundle that category's reference questions in its own `references/` directory. The skill uses them to calibrate core category skills and approximate difficulty while allowing different problem types and reasoning patterns.
3. Add the category to the entry skill's available-categories table and the plugin README's skills table.
4. Add a basic check to the existing Plugin Eval benchmark configuration. Run it and review the response before presenting the new category for review.

Planned categories include advanced data structures (priority queues and tree maps), greedy algorithms, and binary search and sorting. System design is deferred.
