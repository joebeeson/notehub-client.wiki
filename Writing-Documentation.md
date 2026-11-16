# Writing documentation

The README is the billboard: explain why the project is useful, show a first success, and point to the next step. The wiki is the showroom: organize complete task guides, precise reference, and a contributor area. Code and docstrings are the shop floor: keep implementation contracts close to the implementation.

## Voice and examples

- Write to a person doing a task. Lead with the outcome, then explain the relevant behavior.
- Make claims no broader than the code. Distinguish named operation coverage from generic API access, and API acceptance from device synchronization.
- Use the exact public names, parameters, and return contracts from the source.
- Prefer a short complete example with safe placeholders. Never put real tokens, account data, or device identifiers into examples.
- Link to one maintained reference page rather than copying a large operation list into multiple guides.

## Markdown and callouts

Use GitHub-rendered Markdown, descriptive headings, fenced code blocks with language names, and tables for concise comparisons. Use `> [!TIP]`, `> [!NOTE]`, or another GitHub alert only when it changes how a reader succeeds or avoids a real mistake. Keep alerts sparse; prerequisites and ordinary qualifications belong in prose.

## Mermaid diagrams

Use Mermaid when the picture explains interacting parts, branching behavior, or a meaningful feedback loop. OAuth renewal across concurrent requests or event cursor progression with missing/repeated-cursor failures are good candidates. A straight list of steps or a simple sequence belongs in prose.

Every diagram should have a one-sentence introduction that states what relationship it explains. Keep labels short and check that the diagram remains readable on a narrow screen.

## Keep pages current

When a public API changes, update the code docstring, relevant guide or reference page, and README if the change affects the first impression. Review links and code examples in GitHub's renderer before publishing.
