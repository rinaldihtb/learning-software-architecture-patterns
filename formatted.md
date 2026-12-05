# Chapter formatting guide

Use this guide to create consistent architecture-pattern learning notes. It defines the required chapter structure, writing standards, reusable template, and completion checklist.

## Reading format

Every architecture note should follow this order:

| Section | Purpose |
|---|---|
| Title and summary | Name the pattern and explain it in one sentence |
| Learning metadata | State the learning goal, pattern type, and best fit |
| Context | Explain the problem that motivates the pattern |
| Structure | Define the main components and their responsibilities |
| Flow | Show how requests, events, or data move through the system |
| Rules | Document dependency and communication constraints |
| Example | Connect the abstract structure to a concrete use case |
| When to use it | List the conditions that make the pattern suitable |
| When to reconsider it | Identify warning signs and unsuitable contexts |
| Trade-offs | Compare advantages and limitations |
| Design checklist | Provide questions for evaluating an implementation |
| Summary | Explain the entire pattern briefly in plain, easy-to-understand English |
| Key takeaways | Summarize the concepts worth remembering |
| References | Record the sources used to create the note |

## Chapter template

Copy this template when adding another reading note:

````markdown
# [Pattern name]

> [Explain the pattern in one clear sentence.]

| Learning goal | [What should the reader understand after this chapter?] |
|---|---|
| Pattern type | [Monolithic, distributed, integration, data, or another category] |
| Best suited for | [Short description of the most suitable context] |

## Context

[Describe the problem, constraints, or forces that motivate this pattern. Explain why the pattern exists before describing how it works.]

## Structure

| Component | Responsibility | Example |
|---|---|---|
| `[ComponentA]` | [Its responsibility] | [A concrete implementation] |
| `[ComponentB]` | [Its responsibility] | [A concrete implementation] |

```mermaid
flowchart TB
    A[Component A] --> B[Component B]
```

## Request, event, or data flow

[Explain the normal flow step by step. State where the flow begins, what each component does, and what the caller receives.]

```text
Component A -> Component B -> Component C
```

## Rules and constraints

- [Dependency rule]
- [Communication rule]
- [Ownership or isolation rule]
- [Important exception and when it is allowed]

## Example: [use-case name]

[Introduce one realistic scenario that makes the pattern concrete.]

### Components

| Role | Implementation |
|---|---|
| [Role A] | `[ConcreteName]` |
| [Role B] | `[ConcreteName]` |

### Workflow

```mermaid
sequenceDiagram
    participant A as Component A
    participant B as Component B
    A->>B: Request or event
    B-->>A: Result
```

[Explain what the diagram demonstrates and why each responsibility belongs to its component.]

## When to use it

Use this pattern when:

- [Condition that makes the pattern a good fit]
- [Relevant team, domain, scale, or operational condition]
- [Expected benefit]

## When to reconsider it

Consider another pattern when:

- [Condition that conflicts with the pattern]
- [Common warning sign]
- [Scaling, ownership, or complexity concern]

## Trade-offs

### Advantages

- [Advantage and its practical effect]
- [Advantage and its practical effect]

### Limitations

- [Limitation and its practical consequence]
- [Limitation and its practical consequence]

## Design checklist

- [Question that verifies component responsibilities]
- [Question that verifies dependency direction]
- [Question that checks failure handling or operational concerns]
- [Question that reveals accidental coupling]

## Summary

[In one short paragraph, explain the pattern, how it works, and its main trade-off in plain English. Keep it compact enough to understand quickly.]

## Key takeaways

1. [Most important concept]
2. [Important structural or dependency rule]
3. [Main reason to choose the pattern]
4. [Main reason not to choose the pattern]

## References

- [Source title](https://example.com) — [What this source contributed]
````

## Writing standards

### File names

Use this format:

```text
NN. Pattern Name.md
```

Examples:

```text
01. Monolithic Architecture.md
04. Layered Architecture.md
10. Event-Driven Architecture.md
```

Use a two-digit sequence so files remain ordered. Use the pattern's established name and the `.md` extension.

### Headings

- Use one `#` heading for the chapter title.
- Use `##` for standard sections.
- Use `###` only for subsections within a standard section.
- Write headings in sentence case.
- Keep section names consistent across chapters when they serve the same purpose.

### Content

- Define a pattern before evaluating it.
- Explain why a component exists, not only what it is called.
- Use one concrete example throughout a chapter when possible.
- Separate facts from recommendations.
- State trade-offs rather than presenting a pattern as universally good or bad.
- Define specialized terms on first use.
- Prefer short paragraphs and specific examples.
- Add references for claims, definitions, or examples taken from external material.

### Diagrams

- Use a flowchart to explain static structure or dependency direction.
- Use a sequence diagram to explain runtime interaction.
- Keep diagrams focused on the concept taught in the section.
- Match component names in diagrams, tables, and prose.
- Add a short explanation after every diagram.

### Code and identifiers

Use backticks for:

- classes and functions, such as `ProductUseCase`;
- files and directories, such as `src/application`;
- tables and queues, such as `products` or `order.created`;
- commands and configuration values.

Use fenced code blocks only for multiline code, directory trees, or flows.

## Review checklist

Before marking a chapter complete, verify that:

- [ ] The opening sentence defines the pattern clearly.
- [ ] The context explains the problem the pattern addresses.
- [ ] Every major component has a stated responsibility.
- [ ] Dependency or communication direction is explicit.
- [ ] The example follows the rules described earlier.
- [ ] Advantages and limitations include practical consequences.
- [ ] The note explains both when to use and when to avoid the pattern.
- [ ] Diagrams use the same names as the text.
- [ ] Spelling, terminology, and headings are consistent.
- [ ] External claims include references.
- [ ] The summary explains the entire pattern in one short, plain-English paragraph.
- [ ] Key takeaways can be reviewed in under one minute.
