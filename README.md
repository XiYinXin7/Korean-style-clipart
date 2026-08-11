# creating-editorial-scrapbook-images

A reusable Agent Skill for creating or editing warm editorial scrapbook collages: digital diary layouts, Korean lifestyle moodboards, Y2K-inspired paper-cut compositions, and tactile photo collages.

It follows the Agent Skills `SKILL.md` format and is designed to work in skills-compatible agents, including OpenAI Codex when the host environment can inspect images. Rendering the final artwork still requires an image-generation, image-editing, or compositing tool.

## What it standardizes

- one dominant cutout hero
- one denser secondary cluster
- warm paper / scan texture
- torn paper and sparse tape
- handwritten annotations
- tiny editorial metadata
- mixed object scale
- controlled asymmetry
- meaningful negative space
- source-image fidelity checks

It explicitly rejects the usual failure mode where “scrapbook” turns into beige rounded cards with a few stickers glued on top. Civilization survives another day.

## Repository structure

```text
creating-editorial-scrapbook-images/
├── SKILL.md
├── README.md
├── LICENSE
├── PUBLISHING.md
├── references/
│   ├── style-dna.md
│   └── qa-rubric.md
├── examples/
│   └── requests.md
├── scripts/
│   └── validate_skill.py
├── tests/
│   └── activation-cases.md
└── .github/
    └── workflows/
        └── validate-skill.yml
```

## Install

### Project-level

Copy this folder into your project:

```text
.agents/skills/creating-editorial-scrapbook-images/
```

### User-level

Use the skills directory supported by your agent/client. For a cross-client Agent Skills setup, a common location is:

```text
~/.agents/skills/creating-editorial-scrapbook-images/
```

The folder name must match the `name` field in `SKILL.md`.

## Use

Example:

```text
Use creating-editorial-scrapbook-images.
Turn these six photos into a 4:5 warm editorial diary collage.
Keep the person and outfit unchanged.
Theme: Sunday Coffee.
```

The skill can also activate automatically when the agent matches the request to the `description` in `SKILL.md`.

## Important capability note

A Skill is a workflow, not an image model.

If the host agent has an image-generation/editing tool, the skill directs that tool and requires a fidelity/QA pass before delivery.

If the host does not have an image-rendering tool, the skill instructs the agent to return a production-ready art-direction prompt instead of pretending it rendered an image.

## Validate

Run:

```bash
python scripts/validate_skill.py
```

The validator checks:
- required YAML frontmatter
- valid skill name
- folder/name match
- description and compatibility lengths
- required referenced files
- recommended `SKILL.md` line limit

For standards-compliant validation in an environment with the Agent Skills reference CLI installed, you can also run:

```bash
skills-ref validate .
```

## License

MIT.

## Publish

See [`PUBLISHING.md`](PUBLISHING.md) for a ready-to-run GitHub publishing flow.
