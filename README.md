# Project Constellation

**Planned, not released: there is no code yet.** A VS Code extension that shows all your projects as a 3D star map and
checks their structure: files, git, quality, builds. One look tells what is fine, what is forgotten and what is broken.

[Русская версия](README.ru.md)

[![Status](https://img.shields.io/badge/status-planned-lightgrey)](#) [![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE) [![VS Code](https://img.shields.io/badge/VS_Code-extension-007ACC)](https://code.visualstudio.com/api) [![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/) [![three.js](https://img.shields.io/badge/three.js-000000?logo=threedotjs&logoColor=white)](https://threejs.org/) [![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=claude&logoColor=white)](https://claude.com/claude-code)

Code, tests and docs are written by Claude (Anthropic) in Claude Code. Ideas, testing and decisions - Alexey.

## What is planned

| Part | What it will do |
|---|---|
| Star map | projects as 3D models grouped into constellations, lines for shared code, a health ring around each, orbit and zoom; a separate flat grid view |
| Project card | version, tag, checks, a timeline of commits, releases, screenshots and builds, the folder tree with extra and missing items highlighted |
| Files and folders | README, changelog, license, one version everywhere, the project is in its place, no leftovers or duplicates |
| Git and publishing | uncommitted and unpushed work, mirrors in sync, stale branches, tags, CI, personal data in public repositories |
| Quality | tests, branch coverage, fresh mutation reports, known failing tests with their age, help, themes, sounds |
| Builds and work | installers, fresh builds, notes on where the work stopped, the place in the plan |
| Live view | running agents and the queue, latest screenshots, code and disk numbers, usage limits |
| Actions | open, run, fix, push, clean up to the Recycle Bin, publish - each only after its own confirmation |

## Principles

- **Your data stays with you.** Folders, rules and the project list live in your local settings, not in this repository.
- **Rules are data.** They live in one file, and a new rule needs no code change.
- **Quiet in the background.** A changed project is checked by itself, the full scan runs by button, and background work
  pauses during performance measurements.
- **Nothing dangerous by itself.** Every change is shown first and waits for confirmation.

## Roadmap

See [docs/PLAN.md](docs/PLAN.md) (in Russian). Build and install instructions will appear here with the first code.

## License

MIT, see [LICENSE](LICENSE). Third-party assets: [LICENSES.md](LICENSES.md).
