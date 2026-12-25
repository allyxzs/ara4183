# Young Pets Chronicler · ARA 4183

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4183/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4183/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Young Pets Chronicler logo">

**Chronicler for young pets with a timeline, described photos, milestones and a look back.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Chronicler for young pets with a timeline, described photos, milestones and a look back. The demo is offline and deterministic: same input, same output, every time.

- Date every entry and describe photos in words: future you will thank present you for the context, not just the picture.
- Young pets grow fast and can get sick fast: feeding, vaccines and socialization timing belong in a plan made with your veterinarian.
- Progress is information, not pressure: a slower week is data for the plan, never a failure of care.
- Everything stays on this device: export a local JSON backup you control; nothing about your pet or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:41830> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Timeline entries planned** = `24.0`
- **Entries written** = `10.0`
- **Entries per week** = `4.0`
- **Weeks to cover** = `5.0`

Outputs:

- **Entries remaining**: `14.0`
- **Needed per week**: `2.8`
- **Projected entries**: `24.0`
- **Written so far (%)**: `41.67`

```console
$ ./bin/ara4183 demo
Young Pets Chronicler
{"agent": "ara4183", "name": "Young Pets Chronicler", "inputs": [24.0, 10.0, 4.0, 5.0], "result": [14.0, 2.8, 24.0, 41.67]}
$ ./bin/ara4183 calculate 24.0 10.0 4.0 5.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4183","port":41830}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Data about your pet and about you never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: it does not replace a veterinarian and gives no diagnosis or treatment. Health decisions belong with your vet; in an emergency, seek veterinary care immediately. Young pets grow fast and can get sick fast: feeding, vaccines and socialization timing belong in a plan made with your veterinarian.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (41xx · Pets, Domestic Animals & Animal Care).
