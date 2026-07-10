# Rust Style Guide Skill

This repository contains a Rust style guide that can be packaged as a skill for AI coding agents. The goal is to give agents concrete, opinionated defaults for writing idiomatic Rust in the project owner's preferred style.

The packaged skill consists of `SKILL.md`, `agents/openai.yaml`, focused policy pages under `guidelines/`, and procedures under `workflows/`. Authoring files live under `authoring/`; ordinary skill use loads only the router and relevant guidelines or workflows.

## Start Here

- [SKILL.md](SKILL.md): skill entrypoint and root router for progressive disclosure.
- [agents/openai.yaml](agents/openai.yaml): UI metadata for the packaged skill.
- [guidelines.md](guidelines.md): guideline index for the packaged skill.
- [guidelines/](guidelines): focused Rust style policy pages.
- [workflows/](workflows): procedural workflows for larger tasks.
- [authoring/DRAFTING.md](authoring/DRAFTING.md): maintenance entrypoint for decisions, ownership, and page shape.
- [AGENTS.md](AGENTS.md): repository instructions for AI coding agents.

## Research

The source research reports live in [.ai/research/](.ai/research). They were used to synthesize the outline and decision register. Treat them as background material, not as final policy.

## Intended Style

The guide should be Rust-idiomatic with an OO-leaning default:

- Prefer structs with methods and clear encapsulation when natural.
- Do not force inheritance-shaped designs into Rust.
- Prefer enums for closed sets and traits for open extension points.
- Prefer explicit, compiler-backed types over primitive-heavy APIs.
- Keep public library guidance stricter than internal application guidance.

## Maintenance

Start with [authoring/DRAFTING.md](authoring/DRAFTING.md). It routes to the decision register, ownership map, and page template. Run `bash checks/check.sh` before committing skill changes.

## mdBook

The guide can be built as an mdBook for browsing:

```sh
mdbook build
mdbook serve --open
```

Book source lives under [src/](src). The book source uses symlinks to expose packaged skill files without duplicating the canonical copies at the repository root.

GitHub Pages deployment is handled by [.github/workflows/deploy.yml](.github/workflows/deploy.yml). For first-time setup, set the repository's Pages source to "GitHub Actions" under Settings > Pages. Pushes to `main` will build the book and deploy the generated [book/](book) output.

## Packaging Model

The skill uses progressive disclosure:

- `SKILL.md` stays small and routes tasks to relevant guidelines and workflows.
- `agents/openai.yaml` provides user-facing skill metadata.
- `guidelines.md` indexes the available guideline pages.
- Focused policy pages live under `guidelines/`.
- Procedural pages live under `workflows/`.
- Repository-only authoring and research material lives under `authoring/` and `.ai/research/`; ordinary skill routing does not link it.
