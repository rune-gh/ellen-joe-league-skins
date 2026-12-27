<p align="center">
  <img src="assets/ellen-joe-icon.png" alt="Ellen Joe project icon" width="160" height="160">
</p>

<h1 align="center">Ellen Joe League Skins</h1>

<p align="center">Ellen Joe from Zenless Zone Zero, brought to League of Legends.</p>

> [!WARNING]
> **The Ellen Joe custom skin for Talon no longer works since Riot updated Vanguard.** The files and installation instructions are here for reference only.

<p align="center">
  <a href="https://github.com/rune-gh/ellen-joe-league-skins/releases/tag/talon-v2.4.0"><img alt="Talon v2.4.0 prerelease" src="https://img.shields.io/badge/Talon-v2.4.0-crimson"></a>
  <img alt="No longer working" src="https://img.shields.io/badge/status-no_longer_working-red">
  <a href="https://github.com/rune-gh/ellen-joe-league-skins/actions/workflows/validate.yml"><img alt="Package validation" src="https://github.com/rune-gh/ellen-joe-league-skins/actions/workflows/validate.yml/badge.svg"></a>
</p>

<p align="center">
  <a href="https://github.com/rune-gh/ellen-joe-league-skins/releases/tag/talon-v2.4.0">Release files</a> ·
  <a href="docs/INSTALLATION.md">Original installation guide</a> ·
  <a href="docs/KNOWN_ISSUES.md">Known issues</a> ·
  <a href="CREDITS.md">Credits</a>
</p>

## Skins

| Champion | Version | Status | Download |
| --- | --- | --- | --- |
| Talon — base skin | 2.4.0 | No longer works in-game | [Download .fantome](https://github.com/rune-gh/ellen-joe-league-skins/releases/download/talon-v2.4.0/Ellen_Joe_Talon_V2_4.fantome) |

This repository is dedicated to **Ellen Joe custom skins for League of Legends**. Talon is the first maintained skin here. The original Ellen Joe Samira mod is credited as an input to this adaptation; it is not presented as a separately maintained release.

## Ellen Joe × Talon

- Ellen model re-proportioned to an upright Talon rig, with right-hand scissors.
- Animated 16-joint shark tail and hand-on-hip idle.
- Bent-elbow homeguard, low lateral tail sway, compact melee Q, and repaired E wall-vault clips.
- Adapted recall choreography with 17 particle events and 12 effect definitions.

<p align="center"><img src="assets/skin-preview.png" alt="Existing Ellen Joe Talon package preview; not a v2.4 in-game screenshot" width="320"></p>

The preview above comes from the skin package. The portrait at the top is AI-generated project artwork; neither image establishes in-game compatibility.

## Installation

The [original installation guide](docs/INSTALLATION.md) includes instructions for verifying the package checksum. A matching checksum only confirms that the file is intact.

## Validation and compatibility

The supplied v2.4 reports record **80 passing offline package/motion checks**, plus recall dependency and transition checks. These are historical build reports, not fresh in-game results. No League patch has been verified in-game for this release. [Known issues](docs/KNOWN_ISSUES.md) tracks the remaining checks and retained compromises.

The repository's CI separately verifies the published package checksum, ZIP integrity, and metadata. Run it locally with Python 3.10+:

```sh
python3 scripts/verify_package.py
```

## Repository layout

```text
assets/                  Project icon and package preview
skins/talon/2.4.0/        Installable skin, metadata, checksum
tools/talon/             Preserved build and inspection scripts
docs/                    Installation, build notes, known issues, validation
scripts/                 Lightweight package verification
.github/                 CI and contribution templates
```

See [build notes](docs/BUILDING.md) before using the legacy tooling: the saved source snapshot does not include the complete cold-build environment.

## Contributing

Bug reports, in-game validation, and Ellen Joe adaptations are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), retain source credits, and include the League patch and skin version in reports.

## Credits and rights

Built on **aemeth talon by ceerel** (rig and animations) and **ellen joe samira by disco** (Ellen model and recall), as recorded in the package metadata. See [CREDITS.md](CREDITS.md) for provenance and asset-rights notes.

Unofficial fan project. Not affiliated with Riot Games or HoYoverse.
