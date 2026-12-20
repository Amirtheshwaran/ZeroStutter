# ZeroStutter

Tries Windows scheduling tweaks on one running game, measures frame pacing before and after, and puts every setting back.

[![CI](https://github.com/Amirtheshwaran/ZeroStutter/actions/workflows/ci.yml/badge.svg)](https://github.com/Amirtheshwaran/ZeroStutter/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

It changes one process at a time, and you judge the result from captures instead of by feel.

## What it does

- **Tunes one process.** CPU priority, CPU Sets on hybrid chips, power throttling and, if you ask for it, core parking.
- **Measures with [PresentMon](https://github.com/GameTechDev/PresentMon).** Reports median to 99.9th percentile frame intervals and warns when two captures should not be compared.
- **Always cleans up.** A second process watches the session and restores your settings even if the app is killed. It checks the process id and its start time, so it never touches a program that reused the id.
- **Stays out of the game.** No injection, drivers, telemetry or login tasks.

## First real test

![Frame intervals for a baseline and a tuned run of Cyberpunk 2077](docs/testing/cyberpunk-2026-10-02-chart.svg)

In Cyberpunk 2077 the settings applied and restored correctly, but the tuned run was not better. Its 99th percentile went from 12.1 ms to 22.2 ms, and the game kept switching display modes, so the pair does not prove anything either way. [Read the report](docs/testing/2026-10-02-cyberpunk.md).

That is one pair on one PC. Repeated runs on more hardware are the next step, and [results that show no change](https://github.com/Amirtheshwaran/ZeroStutter/issues/3) are welcome.

## Try it

Needs 64-bit Windows 10 (1709) or newer. There is no tagged release yet.

1. Download `ZeroStutter-Windows` from a passing [CI run](https://github.com/Amirtheshwaran/ZeroStutter/actions/workflows/ci.yml) and extract all of it, or build it with `Build-Package.ps1`.
2. Start your game, open `ZeroStutter.exe`, and pick the game from the list.
3. Start a session. **Stop & restore** undoes it, and so does closing either program.

Prefer a terminal?

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\ZeroStutter.ps1 -Game cs2
```

The [guide](docs/guide.md) covers captures, every option, recovery after a crash, and the tests.

## Limits

It cannot fix shader compilation, asset streaming, a maxed-out GPU, heat or network lag. Games with anti-cheat may refuse the changes, so check their rules first.
