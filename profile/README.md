# Khipufy Demo

A sample online store split into 16 repos, so you can see what [Khipufy](https://github.com/davidcasr/khipufy) finds in a company's code. **It is not a real company.**

**[Open the live demo](https://preview-bstv--khipufy.amplify.app/app/demo)**, no account needed.

## What to look for

[legacy-backoffice](https://github.com/khipufy-demo/legacy-backoffice) is an old PHP system that skips the other services and goes straight to their tables:

| Table | Owner | What `legacy-backoffice` does |
|---|---|---|
| `accounting.order` | [accounting](https://github.com/khipufy-demo/accounting) | Reads it, writes to it and changes its columns |
| `accounting.orderitem` | [accounting](https://github.com/khipufy-demo/accounting) | Reads it for sales reports |
| `accounting.shipping` | [accounting](https://github.com/khipufy-demo/accounting) | Exports it every night |
| `catalog.products` | [product-catalog](https://github.com/khipufy-demo/product-catalog) | Reads it and changes prices in bulk |

Neither owner can tell from its own code. Khipufy finds it by reading all the repos together.

## Where the code comes from

- **15 repos** are modified copies of parts of the [OpenTelemetry Demo](https://github.com/open-telemetry/opentelemetry-demo) (Apache 2.0), split into one repo per service. Author names and emails were replaced with pseudonyms.
- **`legacy-backoffice`** was written for this demo. Its authors and history are invented.

Each repo has a `NOTICE` file with the details. Not affiliated with or endorsed by the OpenTelemetry project.

---

## En español

Una tienda en línea de ejemplo, repartida en 16 repos, para mostrar lo que [Khipufy](https://github.com/davidcasr/khipufy) encuentra en el código de una empresa. **No es una empresa real.** [Abre la demo en vivo](https://preview-bstv--khipufy.amplify.app/app/demo), sin registro.

Empieza por `legacy-backoffice`: lee y escribe directo en tablas de `accounting` y `product-catalog`, sin pasar por esos servicios.
