# AGENTS.md

## Commands

This repository holds Markdown skills and one shell installer. It has no build, test suite, typecheck or dev server; do not invent one.

- Lint the installer: `bash -n install.sh` (shellcheck is not part of the toolchain).
- Exercise the installer without touching your real setup, from a local clone whose `origin` has the branch:
  `SKILLS_SRC=<scratch>/src SKILLS_REF=<branch> SKILL_TARGET_DIRS=<scratch>/target ./install.sh dev-flow`
- Preview the release notes a version will get (same awk as `.github/workflows/release.yml`):
  `awk -v skill=<name> -v ver=<version> '/^## /{s=($0=="## " skill);v=0;next} /^### /{if(s&&$0=="### " ver){v=1;next} if(v)v=0} v{print}' CHANGELOG.md`

## Hazards

- `./install.sh` with no overrides clones or pulls `RomkaLTU/skills@main` into `~/.local/share/agent-skills/` and replaces symlinks in `~/.claude/skills`, `~/.cursor/skills` and `~/.config/opencode/skill`. Always set `SKILLS_SRC` and `SKILL_TARGET_DIRS` when testing.
- Every merge to `main` that touches `skills/*/SKILL.md` or `CHANGELOG.md` tags `<name>-v<version>` and publishes a GitHub Release for any version not yet tagged. A version bump is a release.
- A skill change ships to Skills CLI users only with a bumped version, because `npx skills update` reads the frontmatter version, not tags.
- Release notes match exact lines: `## <name>` must equal the skill directory name and `### <version>` must equal the version string, with no trailing text or spaces. A mismatch publishes the fallback note "See CHANGELOG.md".
- The release workflow reads top-level `version:` or `metadata.version:` from YAML frontmatter. `skills/trau/SKILL.md` is synced from `trau skill export` (trau ADR 0440) and keeps its version under `metadata:`.
- `.serena/` and `skills/*-workspace/` are gitignored local state; never commit them.
