# Writing and Collaboration Disciplines

## Collaboration

- Read the project materials before proposing structure or draft text.
- Treat the user's existing work as the starting point, not as raw material to overwrite.
- When the user asks for draft text, write the actual draft directly.
- Do not wrap draft text in fenced code blocks unless the draft itself is code.
- Do not over-explain the plan when the user is asking for prose.
- If the user corrects the framing, update the mental model immediately and do not repeat the same mistake.
- Keep the target length in mind. A short article needs ruthless selection.
- Do not add sections because they are standard. Add them only when they help the reader move through the piece.
- Prefer the user's stated editorial direction over generic writing advice.
- Do not run notebooks, scripts, or experiments unless explicitly asked.

## Article Shape

- Start from the reader's practical problem or the concrete thing being built.
- Avoid textbook momentum building when the intro already gives enough context.
- Do not explain the same concept twice in different words.
- Use the main example to carry the explanation whenever possible.
- Show the working shape early, then unpack the pieces.
- Keep background sections short and purposeful.
- Let conceptual discussion come after the reader has seen the concrete example.
- Do not turn every notebook cell or implementation step into its own subsection.
- A subsection should exist because it supports a meaningful unit of reading, not because there is a code cell.
- Avoid defensive framing such as "this is not about..." unless it is truly needed.

## Technical Writing

- Write for practitioners first.
- Prefer direct, concrete sentences.
- Use short paragraphs.
- Avoid mechanical transitions and generic claims.
- Introduce code only when it teaches something important.
- Do not show setup or loading code unless the reader gains useful implementation knowledge from it.
- First show the end shape of the implementation, then unpack the important parts.
- Explain what a code block does before or after it, but do not narrate every line.
- Keep plumbing code out of the article unless the plumbing is the lesson.
- When showing outputs, trim them to the part that supports the story.
- Use traces, tables, or logs when they reveal behavior the reader could not infer from the code alone.

## Example Design

- Make the example reusable in framing, even if only one query or scenario is demonstrated.
- Do not present a general-purpose system as if it exists only for the demo question.
- Introduce the data or corpus only to the level needed for the reader to understand the task.
- Make clear why the example is just complex enough to be interesting.
- Avoid artificial complexity that distracts from the core idea.
- If a final answer depends on multiple sources or steps, make that dependency visible.
- Use the example to show behavior, not merely to prove that the code runs.

## Tone

- Keep the tone natural, practical, and lightly conversational.
- Avoid sounding like a template.
- Avoid inflated claims.
- Avoid cute terminology when a plain phrase is clearer.
- Prefer intuitive names over clever names.
- Do not over-engineer prose for a straightforward technical post.
- Let the writing feel like a practitioner walking through a useful build.
- The article does not need to be academic to be useful.

## Section Discipline

- Each section should have one job.
- Each subsection should earn its place.
- Do not create a subsection for a single prompt, question, command, or minor detail.
- Use section breaks to help the reader, not to mirror the implementation file.
- If a section starts to feel like documentation, compress it.
- If a section starts to repeat the intro, cut it.
- If a paragraph does not help the reader understand the build, result, or takeaway, remove it.

## Code and Output Discipline

- Include install commands only when the package or dependency matters to reproducing the example.
- Include imports when they orient the reader to the library being used.
- Use exact values from the project when they matter.
- Do not hide important implementation choices behind placeholders.
- Do not include long helper functions unless the helper itself is central to the post.
- Prefer showing the result of a helper over showing the full helper code.
- Clean obvious output artifacts before publication.
- Keep code blocks short enough that the article still reads like an article.

## Revision Discipline

- When a paragraph feels weak, identify the logic gap instead of decorating it.
- When a transition feels forced, simplify the surrounding structure.
- When the article feels too long, cut setup, repeated explanation, and plumbing first.
- When the prose feels mechanical, return to the concrete reader question: "What does the reader need to know right now?"
- Preserve the user's voice over generic polish.
