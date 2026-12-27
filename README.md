# Child Safety at Home Organizer · ARA 5671

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5671/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5671/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Child Safety at Home Organizer logo">

**child safety at home organizer with cards, collections, records and shared responsibilities.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

child safety at home organizer with cards, collections, records and shared responsibilities. The demo is offline and deterministic: same input, same output, every time.

- Everything in its place: kit, documents and contacts named once, and an emergency stops starting with a search through drawers.
- Child safety at home is seen from knee height: medicines and cleaners locked high, cords out of reach, and small objects treated as the hazards they are.
- Progress is information, not pressure: a slower safety week is data for the plan, and rehearsing calmly comes before speed to the deadline. In an emergency, call your local emergency number first.
- Everything stays on this device: export a local JSON backup you control; nothing about your home, routines, health or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:56710> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Items to organize (child safety checks at home)** = `24.0`
- **Already organized** = `6.0`
- **Organized per week** = `2.0`
- **Weeks available** = `10.0`

Outputs:

- **Still to organize**: `18.0`
- **Needed per week**: `1.8`
- **Projected organized**: `24.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5671 demo
Child Safety at Home Organizer
{"agent": "ara5671", "name": "Child Safety at Home Organizer", "inputs": [24.0, 6.0, 2.0, 10.0], "result": [18.0, 1.8, 24.0, 25.0]}
$ ./bin/ara5671 calculate 24.0 6.0 2.0 10.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5671","port":56710}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your home, routines and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. It teaches prevention and preparedness only and does not replace emergency services or qualified professionals. In an emergency, call your local emergency number first. Child safety at home is seen from knee height: medicines and cleaners locked high, cords out of reach, and small objects treated as the hazards they are.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (56xx · Safety & First Aid, educational).
