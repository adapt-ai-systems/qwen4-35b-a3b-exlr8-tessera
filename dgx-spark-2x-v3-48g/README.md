# Qwen4 35B-A3B v3-48g on 2x DGX Spark

EXLR8 v3-48g across 2x DGX Spark (TP=2, MXFP8), 12.0M FP8 KV pool, 1M context, 16 slots, DFlash.

## Run it

Requires `tesserax` 0.8.25 or newer.

```bash
# On each of the 2 DGX Spark nodes (start worker ranks first, rank 0 last):
tesserax --recipe git+https://github.com/adapt-ai-systems/qwen4-35b-a3b-exlr8-tessera#31cd5bd0b151d9b1c2e743c2af8246090d38fdf3 serve --rank <0..1> --ranks 2 --peers "$PEERS" --verbs "$VERBS"
```

Or from a local clone of this repository:

```bash
tesserax --recipe ./dgx-spark-2x-v3-48g serve --rank <0..1> --ranks 2 --peers "$PEERS" --verbs "$VERBS"
```

## Configuration

- **Weights:** `kindlingai/Qwen4-35B-A3B-exlr8-k2-k3-k4@05f3b69a6f4b5f8b6a36c4aa1f6a45463507e9ac`
- **Manifest:** `v3-48g`
- **Context / Slots:** 1M max context, 16 slots
- **KV Cache:** 12,582,912 tokens (FP8)
- **Peak Memory:** 107.85 GiB peak / 123.79 GiB total (6.82 GiB min free)

## Measured Results

Tested 2026-12-28 with `tesserax` 0.8.25 on 2x DGX Spark.

| Metric | Result |
|---|---|
| Decode (1 session, code) | 143.9 tok/s |
| Decode (1 session, prose) | 125.6 tok/s |
| Decode (1 session, structured) | 171.2 tok/s |
| Decode (1 session, JSON) | 130.3 tok/s |
| Concurrency aggregate (C=2 / C=4 / C=8) | 410.2 / 477.4 / 560.6 tok/s |
| Cold prefill (8K / 32K / 64K / 128K) | 8,906 / 8,600 / 8,320 / 8,131 tok/s |
| 128K needle retrieval | PASS |
| SparkDash Quality v2 | 96.7% |
| SparkDash Tool Eval | 95/100 |
| RealMark (C=1,2,4) | 2,099.1 (B+) |
| BusinessMark Light (6 tasks) | 78.04% (4/6 passed, 0 API errors) |

Catalog: [adaptaisystems.com/recipes](https://adaptaisystems.com/recipes/)
