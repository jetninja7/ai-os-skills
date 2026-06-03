# AI OS Skills Integration

This repository is a skills library for AI OS automation. The top-level folders are the canonical skill units, and each skill is defined by its `SKILL.md` file with optional `scripts/` assets.

## How to use this repo

1. Start with [README.md](README.md) for the master index and category map.
2. Open the relevant skill folder and read its [SKILL.md](SKILL.md) before making changes or running its scripts.
3. If a skill has scripts, run them from the repository root using the path shown in that skill's instructions.
4. Prefer the most specific skill that matches the user's request instead of inventing a new workflow.

## Skill discovery

- Use the README categories to narrow the search.
- `find-skills` is the utility skill for discovering or installing additional skills.
- `knowledge-graph-reindex` is the utility skill for rebuilding skill discovery if the workspace index changes.

## Maintenance rules

- When adding a new skill, create a new top-level folder with a `SKILL.md` file and optional `scripts/` folder.
- Keep the README skills index updated so new skills remain discoverable.
- Keep skill names, folder names, and script entry points aligned.