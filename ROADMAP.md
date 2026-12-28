# Roadmap

Future scope for this marketplace. These are possible next steps, not implemented features or scheduled commitments.

## Tech Interview Practice

### Next slices

1. Develop one or two advanced data structures reference questions and add the category skill.
2. Use the plugin for basic and advanced data structures practice, tuning the instructions from actual sessions.
   - Once practice gives us confidence in the tuned prompts, expand eval coverage for the supported requests and interview behaviors. Keep the current suite small until then.
3. Start adding reference questions and skills for algorithm categories once that practice has informed the instructions.

### Refine the current experience

- Work through more basic data structures problems and tune the instructions using practice feedback.
- Add deeper and multi-turn evals once the interview experience is working consistently.
- Add more explicit difficulty guidance if practice shows it is needed.

### Add problem categories

- Advanced data structures, including priority queues and tree maps.
- Greedy algorithms.
- Binary search and sorting.
- System design, if that practice becomes useful.

Each category should have its own skill and reference examples. References calibrate the category's core concepts and approximate difficulty; they do not need to cover every possible problem type.

### Evaluate category skill boundaries

The plugin exists because ordinary ChatGPT Web conversations generated inconsistent practice questions. Consistently relevant, useful questions are the goal; reducing duplicated instructions is secondary.

Keep separate category skills while practice establishes their boundaries and guidance. When advanced data structures is added, compare the categories using practice feedback and evals. Consider consolidating skills only if the evidence shows that explicit category selection and organized references preserve question quality and consistency. Similar-looking instructions alone are not a reason to collapse the skills.

### Broaden the terminology

As algorithm and system design skills are introduced, broaden data-structure-specific descriptions and shared guidance to cover each category's core concepts. For example: “Bundled examples calibrate the category's core concepts and approximate difficulty.”
