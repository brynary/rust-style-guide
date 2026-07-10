# Drafting Instructions

Use these rules when adding or reshaping guideline and workflow pages.

## Priorities

1. Resolve policy in [DECISIONS.md](DECISIONS.md) before editing policy pages.
2. Keep [SKILL.md](SKILL.md) and [guidelines.md](guidelines.md) as small routers.
3. Keep policy in `guidelines/` and task procedures in `workflows/`.
4. Make every rule mechanical enough for an agent to apply.

## Page Rules

- Use [TEMPLATE.md](TEMPLATE.md) for every guideline page.
- Give each rule exactly one owner page. A sibling may include one linked reminder, not a second explanation or example.
- Keep guideline pages at or below 100 lines.
- Keep `Rule` to a direct default and `Why` to one short paragraph.
- Prefer 4-8 high-signal bullets in `Do` and `Avoid`; do not state the same rule positively and negatively unless the prohibition prevents a common mistake.
- Include one focused example, normally no more than 40 lines, that demonstrates only the owning page's rules.
- Include only exceptions an agent is likely to encounter.
- Do not re-teach Rust syntax, standard types, or common library behavior.
- Put unresolved choices in `Decision Points`, not prose.

## Progressive Disclosure

- Router and classification pages identify context and link to owners; they do not summarize detailed policy.
- Workflows may assemble commands and checks from policy pages, but do not redefine policy.
- Link guideline and workflow files directly from [SKILL.md](SKILL.md) or [guidelines.md](guidelines.md).
- Load only the pages relevant to the current task.

## Scope Rules

- Keep library/application differences explicit when the answer changes.
- Treat independently consumed APIs as stricter than coordinated application internals.
- Add advanced topics only when they affect likely agent output.
- Keep planning files and research reports out of the packaged skill.
