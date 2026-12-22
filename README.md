# Home Access Audit · ARA 3860

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Home Access Audit logo">

**Accessibility evaluator for accessible home with a local checklist and exportable report.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Accessibility evaluator for accessible home with a local checklist and exportable report. The demo is offline and deterministic: same input, same output, every time.

- A checklist is a starting point, not a professional accessibility audit: test with real people and assistive technology.
- Fix critical barriers first: one blocker can exclude someone completely.
- Record the exact step where the barrier appears so the fix can be verified.
- Pass rate improves only when the same items are rechecked after the fix.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:38600> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Checklist items checked** = `24.0`
- **Items passing** = `16.0`
- **Critical barriers found** = `5.0`
- **Minutes to fix one item** = `17.0`

Outputs:

- **Pass rate (%)**: `66.67`
- **Items to fix**: `8.0`
- **Estimated fix time (min)**: `136.0`
- **Critical share of failures (%)**: `62.5`

```console
$ ./bin/ara3860 demo
Home Access Audit
{"agent": "ara3860", "name": "Home Access Audit", "inputs": [24.0, 16.0, 5.0, 17.0], "result": [66.67, 8.0, 136.0, 62.5]}
$ ./bin/ara3860 calculate 24.0 16.0 5.0 17.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3860","port":38600}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning and practice aid, not a professional accessibility audit and not health advice: every number is one you type, the demo is deterministic offline, and no assistive technology, screen reader, captioning or sign-language service runs inside this agent. Real accessibility is verified with disabled people using their own technology; legal duties (for example WCAG conformance claims or local accessibility law) need qualified professionals and official sources.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (38xx · Accessibility, Inclusion & Independent Living).
