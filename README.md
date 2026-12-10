# Ghost Skills

This repository contains reusable Copilot skills. Each skill is stored independently under `skills/<skill-name>/`.

## Skill catalog

| Skill | Version | Purpose | Status |
| --- | --- | --- | --- |
| [first-principles-learning](skills/first-principles-learning/SKILL.md) | 1.3.0 | Teach or derive a concept from stated premises and foundational constraints. | Active |

## Repository scope

The repository is a collection of reusable skills, not a single application. Keep repository-level discovery and conventions in this README. Add a machine-readable manifest only when automation or the number of skills makes README-only discovery insufficient.

## Naming and layout

- Use lowercase hyphenated skill names.
- Store each skill at `skills/<skill-name>/SKILL.md`.
- Keep the directory name, frontmatter `name`, and skill references consistent.
- Add supporting files only when a concrete need exists. Do not add empty `references/`, `scripts/`, or `assets/` directories.

## Versioning and changes

- Use per-skill semantic versions in `metadata.version`.
- Use `metadata.created` and `metadata.last_modified` in `YYYY-MM-DD` form.
- Keep a skill-local `CHANGELOG.md`.
- Increment patch versions for wording-only changes, minor versions for behavior or capability changes, and major versions for scope or compatibility changes.
- Use namespaced release tags in the form `<skill-name>-v<semver>`, for example `first-principles-learning-v1.3.0`.

## Release checklist

1. Update `metadata.version` in `skills/<skill-name>/SKILL.md`.
2. Update `metadata.last_modified` to the release date.
3. Update `skills/<skill-name>/CHANGELOG.md` with a dated heading matching the new semantic version.
4. Verify the directory name, frontmatter `name`, and `metadata.version` are consistent.
5. Verify the changelog version, metadata version, and intended release tag all match.
6. Validate the frontmatter and inspect the final diff.
7. Commit the release with the skill changes.
8. Create `<skill-name>-v<semver>` on that exact commit.
9. Push the release commit and the namespaced tag.
