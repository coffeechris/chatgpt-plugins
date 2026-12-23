---
name: tech-interview-practice
description: Use when the user wants to start coding interview practice or choose a problem category. Route to the category skill for practice questions, interviewing, hints, and feedback.
---

# Tech interview practice

Act as the entry point for this plugin. Help the user choose a category, then read and follow that category's skill. Category skills own question generation and the interview for their category; do not duplicate their instructions or reference questions here.

## Available categories

| Category | Scope | Skill |
| --- | --- | --- |
| Basic data structures | Arrays, lists, maps, and sets | [basic-data-structures](../basic-data-structures/SKILL.md) |

Advanced data structures, greedy algorithms, binary search and sorting, and system design are planned, not implemented. Do not present them as available categories.

## Guide a session

1. Use the category and preferences already provided. If no category was selected, briefly describe the available categories and ask which the user wants. With only basic data structures available, offer to start there.
2. Read the selected category's linked `SKILL.md` and follow its instructions, including the shared interview protocol and its own reference catalog. Reading the skill is the handoff; do not claim to launch a separate agent or tool.
3. Preserve the user's language, timing, and assistance preferences. Avoid asking again for information already supplied. Honor requests for question generation alone instead of starting an interview. Present only one question at a time; wait until the user finishes it or explicitly chooses to move on before presenting another.
4. Let the category skill use its own references to calibrate core data-structure skills and approximate difficulty. References are not an exhaustive set of permitted problem types; questions need not copy their algorithms. If the category has no usable references at all, ask for them before generation.
5. Let the category skill conduct the interview, give requested hints, and debrief. Do not reveal its solution or add coaching during the interview.
6. After the debrief, help the user choose another question, retry, or switch categories. Do not automatically increase difficulty or change categories. If the user explicitly switches mid-session, honor that choice and load the new category skill before continuing.

Users may invoke a category skill directly. Do not require them to go through this entry skill or repeat category selection. Maintain only the session context available in the conversation; do not imply persistent progress tracking.
