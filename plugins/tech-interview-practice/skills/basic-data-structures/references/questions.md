# Basic data structures reference catalog

Read the reference questions to calibrate the intended data-structure skills and approximate difficulty. They illustrate the category; they do not limit generation to their problem types, algorithms, or output formats. Generate varied tasks whose core solution uses basic data structures, even when that task has no matching reference.

| Reference | Primary competency |
| --- | --- |
| [Inventory command processor](map-inventory-command-processor.md) | Map updates and state management over an ordered command sequence. |
| [Order fulfillment](list-order-fulfillment.md) | Coordinated traversal of two lists using independent indexes and remaining quantities. |
| [Event deduplication and aggregation](set-map-event-deduplication.md) | Set membership for lifetime deduplication and map-based customer/event-type aggregation in a stateful service. |

These are reference examples within the same `basic-data-structures` skill, not separate skills. Do not reveal the reference's intended approach or calibration notes when presenting a generated question.

Submit bundled reference additions or edits through a pull request. Keep each question in a separate Markdown file in this directory and link it here. Conversation examples are temporary inputs and do not change these files.

## Suggested format for each example

```markdown
## Reference: <title or identifier>

### Problem
<Full statement, input/output contract, and constraints.>

### Examples
<Inputs and expected outputs, with explanations where useful.>

### Interviewer notes (optional)
<Intended data structure, reasoning pattern, expected complexity,
edge cases, and the category skills this example illustrates. These are
calibration notes, not rules requiring generated questions to copy the solution.>

### Source (optional)
<Attribution or source link. Include the actual problem text above;
a link alone is not a usable reference.>
```
