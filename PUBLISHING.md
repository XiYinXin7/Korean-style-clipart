# Publishing to GitHub

This repository is ready to publish as-is.

## With GitHub CLI

From inside the repository folder:

```bash
git init
git add .
git commit -m "Initial release: creating-editorial-scrapbook-images v1.0.0"
git branch -M main
gh repo create creating-editorial-scrapbook-images --public --source=. --remote=origin --push
```

## With the GitHub website

1. Create a new public repository named `creating-editorial-scrapbook-images`.
2. Do not add a generated README, license, or `.gitignore` during repository creation; this package already contains the files it needs.
3. Upload the contents of this folder to the repository root.
4. Keep `SKILL.md` at the repository root.
5. Create a release/tag named `v1.0.0` after the first commit if you want a stable installable version.

## Suggested repository description

> Agent Skill for warm editorial scrapbook collages, digital diary layouts, Y2K paper-cut moodboards, and source-faithful photo compositions.

## Suggested topics

`agent-skills`, `codex`, `skill`, `image-generation`, `image-editing`, `scrapbook`, `collage`, `moodboard`, `editorial-design`
