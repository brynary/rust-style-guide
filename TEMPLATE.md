# Guideline Page Template

Guideline pages must stay at or below 100 lines and use this structure:

```markdown
# Guideline Name

## Rule

One sentence the agent can follow by default.

## Why

One short practical paragraph.

## Do

- Four to eight preferred patterns or conventions.

## Avoid

- Four to eight common mistakes not already stated in `Do`.

## Example

One focused example, normally no more than 40 lines.

## Exceptions

- Narrow cases where the default may be broken.
```

Optional sections are `Activation`, `Library vs Application`, `Async Notes`, `Public API Notes`, `Safety Notes`, and `Decision Points`.

Use `Activation` for conditional or advanced pages. Sibling rules belong in one-line links to their owner pages, not repeated prose or examples.
