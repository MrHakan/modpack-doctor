# Modpack Doctor

A browser-based crash and maintenance toolkit for Minecraft modpacks: drop in a crash log or your mod folder and get a diagnosis, likely culprits and a fix plan, without uploading anything.

[![Live demo](https://img.shields.io/badge/live%20demo-mrhakan.github.io%2Fmodpack--doctor-22c55e?style=for-the-badge&logo=githubpages&logoColor=white)](https://mrhakan.github.io/modpack-doctor/)
![JavaScript](https://img.shields.io/badge/javascript-vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Minecraft](https://img.shields.io/badge/minecraft-Fabric%20%7C%20Forge%20%7C%20NeoForge%20%7C%20Quilt-62B47A?style=for-the-badge)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue?style=for-the-badge)](LICENSE)

![Modpack Doctor diagnosing the sample Mixin crash](docs/screenshot.webp)

Everything runs in your browser. Logs, JAR metadata, pack inventories and snapshots stay
on your machine unless you copy or share a sanitized summary yourself.

## Features

### Crash diagnosis

- Drop `latest.log`, `debug.log`, crash reports or PrismLauncher/MultiMC output; several files can be combined
- Detects Minecraft version, loader (Fabric, Forge, NeoForge, Quilt), Java, OS, memory and mod count
- Rule-based checks for dependency failures, duplicate mods, Mixin errors, binary incompatibilities, missing classes, Java version and memory problems, configs, native/GPU and OpenGL/LWJGL errors, datapacks/resources and access transformers
- Evidence with line numbers, ranked suspect mods, confidence estimates and a health score
- Report export as Markdown

### Doctor Lab

**Pack scanner**

- Reads `.jar`, `.zip`, `.mrpack`, selected folders or granted Prism/Minecraft instance folders with a built-in ZIP reader
- Parses Fabric, Quilt, Forge and NeoForge metadata, including JARs embedded inside mods
- Dependency graph, missing mandatory dependencies, duplicate mod IDs, client/server side mismatches
- Mixin surface map, Access Widener / Access Transformer inspector, embedded library versions
- Config checks for JSON, TOML, YAML and properties files, datapack/resource/world structure checks
- Safe Boot profile suggestions, per-mod update-risk ("blast radius") score and a pack health dashboard

**Working vs broken**

- Diff a working pack against a broken one: added, removed and version-changed mods, changed configs
- Suspect ranking that combines pack changes, crash evidence and dependency/Mixin blast radius
- Client vs server comparison, local pack snapshots, rollback planner and a "What changed?" timeline

**Interactive debugger**

- Crash fingerprints and similarity to earlier crashes
- Binary search assistant for large suspect sets, quarantine manifest and an ordered fix plan
- Java advisor, memory, startup and performance checks, GPU/driver and shader hints, registry and world checks
- Folder Watch for `logs/latest.log` via the File System Access API

**Reports and tools**

- Privacy redactor for usernames, paths, e-mails, IPs, UUIDs and obvious token fields
- Sanitized issue reports for GitHub or Discord, and shareable links that contain only the diagnosis (never the full log)
- Full pack report, a browser-based "Doctor CLI", a knowledge base and benchmark snapshots

## Usage

Open the [live app](https://mrhakan.github.io/modpack-doctor/), drop a log and click
**Analyze log**. Use **Load sample crash** to try it without your own files.

Run it locally (no build step, no dependencies):

```bash
git clone https://github.com/MrHakan/modpack-doctor.git
cd modpack-doctor
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

### Browser support

Direct folder access and Folder Watch need the File System Access API (Chromium-based
browsers such as Chrome or Edge). Elsewhere, normal file and folder upload still works.

## Safety

The app never changes your Minecraft instance. Quarantine, rollback, Safe Boot and fix
plans are instructions or manifests that you apply yourself. Diagnoses are heuristics, not
proof: back up your instance and worlds before removing mods or changing versions.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html`, `styles.css` | Crash-log intake and diagnosis UI |
| `rules.js` | Crash detection rules (patterns, severity, explanation, fixes) |
| `app.js` | Log parsing, environment detection, scoring and reports |
| `zip-utils.js` | In-browser ZIP/JAR reader |
| `pack-core.js`, `pack-extras.js` | Pack scanner and analysis (`MDPack`) |
| `lab-ui.js`, `lab.css` | Doctor Lab interface |
| `tests/smoke.mjs` | Node.js smoke test for the pack scanner |

The Pages workflow (`.github/workflows/pages.yml`) checks syntax, builds a small test mod
JAR and runs `node tests/smoke.mjs <jar>` against it before deploying.

## License

GPL-3.0. See [LICENSE](LICENSE).
