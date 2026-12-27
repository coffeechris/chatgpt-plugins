# Tech Interview Practice

Practice coding interviews with varied questions focused on the selected category, hints when requested, and coaching after the session. Bundled examples calibrate the core data-structure skills and approximate difficulty.

**Status:** initial basic data structures references are bundled: inventory command processing (maps) and order fulfillment (lists). Question-generation checks are included; full interview behavior and plugin installation remain unverified.

## Skills

| Skill | What it does |
| --- | --- |
| [Tech Interview Practice](skills/tech-interview-practice/SKILL.md) | Entry point: helps choose a problem category and guides the session into its skill. |
| [Basic data structures](skills/basic-data-structures/SKILL.md) | One category skill covering arrays, lists, maps, and sets. Uses reference examples to calibrate varied practice questions, conducts interviews, provides requested hints, and gives coaching afterward. |

Additional problem categories will each have their own skill and distinct reference examples. You can start with the entry skill or invoke a category directly. You can also request questions without a full interview.

## Get started

Install **Tech Interview Practice** from this repository's marketplace. See the [installation instructions](../../README.md#to-install-a-plugin).

Then ask:

> Start an untimed basic data structures coding interview in Python using the bundled reference examples. Give hints only when I ask, and save feedback until the end.

Difficulty is roughly comparable to the reference examples, with flexibility; generated questions can use different tasks and reasoning patterns. Session context stays in the conversation; the plugin has no storage service or execution backend.

## Reference examples

Each category ships with its own curated Markdown reference examples. You do not need to supply examples for ordinary use once they are bundled. The [basic data structures catalog](skills/basic-data-structures/references/questions.md) links to list, map, and set examples used for calibration. The collection is not exhaustive: new questions can have different problem types and solutions, provided basic data structures remain central.

To add or improve bundled references, submit a pull request to this repository with changes to the relevant category's reference catalog. Accepted changes become part of a subsequent plugin update.

You can also paste or attach examples during a practice conversation. Those apply only to that conversation; they do not change the plugin's bundled references.

## Development

- [Architecture](ARCHITECTURE.md): skill responsibilities, reference ownership, and adding categories.
- [Evaluation](EVALUATION.md): the available checks and how to run them with OpenAI's Plugin Eval.
