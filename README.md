# Unreal Game Development Skills

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![Release](https://img.shields.io/badge/release-v0.1.0%20pre--release-orange)](https://github.com/vitorjogos972-ctrl/unreal-game-development-skills/releases/tag/v0.1.0)


Reusable AI-agent instructions for technical art, Blender → Unreal Engine asset pipelines, procedural environments, game-ready characters, modular equipment and cloth.

## Skills

| Skill | Use for |
|---|---|
| [unreal-technical-art-director](skills/unreal-technical-art-director/SKILL.md) | Export contracts, materials, Landscape, foliage, visual QA and performance |
| [unreal-character-equipment-director](skills/unreal-character-equipment-director/SKILL.md) | Anatomy, rigging, skin, hair, clothing, visible equipment and Chaos Cloth |

These skills distill lessons from a game development pilot into project-independent guidance. They are instruction documents, not Blender add-ons, Unreal plugins, MCP servers or automatic asset generators. Private scripts and assets are not bundled.

## Installation

Use a compatible Agent Skills installer (Node.js/npm required for the following command):

```sh
npx skills add vitorjogos972-ctrl/unreal-game-development-skills
```

To select one skill:

```sh
npx skills add vitorjogos972-ctrl/unreal-game-development-skills --skill unreal-technical-art-director
```

Review the source and installer prompts before installation. Alternatively, copy either complete skill folder into the project skills directory supported by your agent (for Claude Code, `.claude/skills/`). Keep the `references` folder alongside `SKILL.md`.

The package follows the [Agent Skills specification](https://agentskills.io/specification). Both skills were recognized and installed locally on Windows using Skills CLI v1.9.1, as reported by the maintainer. Activation and practical execution in Claude Code, Codex, Blender and Unreal Engine remain unvalidated for this public edition.

## Example prompts

- "Audit my Blender-to-Unreal FBX pipeline and test static and skeletal mesh scale before batch export."
- "Design a reusable landscape material and compare its shader cost and visual quality in a controlled scene."
- "Create a modular character with interchangeable garments and validate a simulated cape during running and equipment changes."

## Requirements and limitations

Use a compatible AI agent with access to the relevant project, Blender and Unreal Engine. Exact API support depends on your installed versions. Optional specialist skills and tools are listed in [THIRD_PARTY.md](THIRD_PARTY.md); no external skill is required to read this package. Review licenses before installing tools or using assets.

The technical lessons are reported observations from prior development, not independent benchmarks or guarantees. The public edition has not been executed in Blender or Unreal. It does not guarantee art quality, frame rates or compatibility across engine versions.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [CHANGELOG.md](CHANGELOG.md). Portuguese: [README.pt-BR.md](README.pt-BR.md).

## License

MIT for original content, subject to the publisher holding the necessary rights. Third-party notices and licenses remain applicable; see [THIRD_PARTY.md](THIRD_PARTY.md).
