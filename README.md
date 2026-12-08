# Fintech Video Studio Skill

## Package contents

- `SKILL.md` — main reusable skill instructions.
- `references/character-reference.jpg` — supplied character/style reference.
- `references/character-profile.json` — reusable character profile.
- `templates/scene-manifest.schema.json` — suggested scene-manifest schema.
- `workflows/production-workflow.md` — concise operating sequence.

## Install in Antigravity

1. Extract this ZIP.
2. Copy the `fintech-video-studio` folder into the project's skill directory.
3. For a project-local Antigravity skill, use:
   `.agent/skills/fintech-video-studio/`
4. Ensure the file is named exactly `SKILL.md`.
5. Restart or refresh Antigravity if required so it discovers the skill.
6. Ask Antigravity to inspect the skill and existing project before implementing anything.

Do not delete the old skill until the new skill is installed and verified. If you intentionally want to replace the old one, first back it up, then remove it manually after confirming the new skill is discovered.

## Important

This ZIP provides reusable instructions, templates, and the reference image. It is not an installed API integration or a standalone executable application. Actual image/video generation requires supported provider connections and credentials.
