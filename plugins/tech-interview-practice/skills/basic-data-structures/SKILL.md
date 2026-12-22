---
name: basic-data-structures
description: Use when the user wants coding interview practice with arrays, lists, maps, or sets. Generate reference-guided questions, conduct interviews, give requested hints, and coach afterward.
---

# Basic data structures coding screens

Read [the shared interview protocol](../../references/interview-protocol.md) before starting. Read [the reference catalog](references/questions.md) and any question files it links before generating a question. Apply this category's constraints throughout the session.

## Category boundary

Focus on arrays, lists (including linked lists when supported by references), maps, and sets. Typical operations include traversal, indexing, membership, counting, grouping, and updating collections. Choose only patterns actually supported by the supplied references; this list is not permission to introduce unrelated patterns.

Do not make priority queues, ordered maps, trees, graphs, binary search, sorting, or a greedy strategy the central insight unless the user explicitly changes the category scope. Basic use of a library operation is acceptable only if it does not change the reference's essential reasoning or prerequisites.

## Reference-guided generation

- Identify the reference's core data structure, operations, reasoning pattern, constraints, and expected complexity privately before generating a variant.
- Preserve its essential reasoning and prerequisite knowledge. Change context, names, and concrete inputs; do not merely copy the statement or introduce an extra algorithmic trick.
- Use the references to calibrate scope and complexity. Do not impose difficulty labels, escalation, or a difficulty ladder unless the user supplies instructions later.
- Privately derive a correct solution, complexity, and edge cases. Verify every displayed example against that solution before presenting it.
- Keep the selected reference, solution, pattern label, and hint sequence out of the initial question. Explain the reference relationship after the interview if useful or requested.
- If no usable examples exist, ask the user to paste or attach their Markdown references. Do not substitute generic questions. Treat templates and catalog instructions as documentation, not examples.

Provide only one practice question at a time, with a clear task, inputs, outputs, constraints, and examples. If the user asks for several questions, start with one and wait until they finish it or explicitly choose to move on before presenting the next. For question-only requests, do not start an interview or include a solution unless requested.
