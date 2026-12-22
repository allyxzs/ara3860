# Auditoría de Acceso en Casa · ARA 3860

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Auditoría de Acceso en Casa logo">

**Evaluador de accesibilidad en hogar accesible con lista local e informe exportable.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Evaluador de accesibilidad en hogar accesible con lista local e informe exportable. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Una lista es un punto de partida, no una auditoría profesional de accesibilidad: prueba con personas reales y tecnología de apoyo.
- Corrige primero las barreras críticas: un bloqueo puede excluir a alguien por completo.
- Registra el paso exacto donde aparece la barrera para poder verificar la corrección.
- La tasa de aprobación solo mejora cuando los mismos ítems se revisan tras la corrección.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:38600> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Ítems de la lista revisados** = `24.0`
- **Ítems aprobados** = `16.0`
- **Barreras críticas encontradas** = `5.0`
- **Minutos para corregir un ítem** = `17.0`

Salidas:

- **Tasa de aprobación (%)**: `66.67`
- **Ítems por corregir**: `8.0`
- **Tiempo estimado de corrección (min)**: `136.0`
- **Parte crítica de los fallos (%)**: `62.5`

```console
$ ./bin/ara3860 demo
Home Access Audit
{"agent": "ara3860", "name": "Home Access Audit", "inputs": [24.0, 16.0, 5.0, 17.0], "result": [66.67, 8.0, 136.0, 62.5]}
$ ./bin/ara3860 calculate 24.0 16.0 5.0 17.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3860","port":38600}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación y práctica, no auditoría profesional de accesibilidad ni consejo de salud: cada número lo escribes tú, la demo es determinista sin conexión y ninguna tecnología de apoyo, lector de pantalla, subtitulado o servicio de lengua de señas corre dentro de este agente. La accesibilidad real se verifica con personas con discapacidad usando su propia tecnología; los deberes legales (por ejemplo afirmaciones de conformidad WCAG o la ley local de accesibilidad) piden profesionales cualificados y fuentes oficiales.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, textos alternativos - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (38xx · Accessibility, Inclusion & Independent Living).
