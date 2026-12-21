# Money Math Pattern Finder · ARA 3376

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Spots the pattern in budgets and change from three values and predicts a later term.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Spots the pattern in budgets and change from three values and predicts a later term. The demo is offline and deterministic: same input, same output, every time.

- Three values fit many patterns; the quadratic is the simplest honest guess.
- If the jump growth is zero, you are looking at a plain arithmetic run.
- Predict far, then test with a fourth real value before believing.
- Patterns in nature approximate; they rarely obey exactly.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:33760> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **First value** = `20.0`
- **Second value** = `21.0`
- **Third value** = `23.0`
- **Predict term number** = `12.0`

Outputs:

- **Predicted term**: `86.0`
- **First jump**: `1.0`
- **Jump growth**: `1.0`
- **Average jump**: `1.5`

```console
$ ./bin/ara3376 demo
Money Math Pattern Finder
{"agent": "ara3376", "name": "Money Math Pattern Finder", "inputs": [20.0, 21.0, 23.0, 12.0], "result": [86.0, 1.0, 1.0, 1.5]}
$ ./bin/ara3376 calculate 20.0 21.0 23.0 12.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3376","port":33760}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

This is a playful learning aid: formulas are exact for the model shown (arithmetic steps, quadratic pattern fit, square/circle geometry), but real-world patterns can break the model. Probability here is for dice, coins and classroom play — never betting advice. Check surprising results by hand; that is where the learning is.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
