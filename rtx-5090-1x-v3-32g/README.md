# Qwen4 35B-A3B v3-32g on 1x RTX 5090

EXLR8 v3-32g on 1x RTX 5090 (32 GB), MXFP8 weights, 384K FP8 KV pool, 262K context, 2 slots, DFlash.

## Run it

Requires `tesserax` 0.8.25 or newer.

```bash
tesserax --recipe git+https://github.com/adapt-ai-systems/qwen4-35b-a3b-exlr8-tessera#a4b59e34c397966432e2294bed55bc6901e98f1f serve
```

Or from a local clone of this repository:

```bash
tesserax --recipe ./rtx-5090-1x-v3-32g serve
```

## Configuration

- **Weights:** `kindlingai/Qwen4-35B-A3B-exlr8-k2-k3-k4@05f3b69a6f4b5f8b6a36c4aa1f6a45463507e9ac`
- **Manifest:** `v3-32g`
- **Context / Slots:** 256K max context, 2 slots
- **KV Cache:** 393,216 tokens (FP8)
- **Peak Memory:** 29.65 GiB peak / 31.36 GiB total (1.71 GiB min free)

## Measured Results

Tested 2026-12-28 with `tesserax` 0.8.25 on 1x RTX 5090.

| Metric | Result |
|---|---|
| Decode (1 session, code) | 324.6 tok/s |
| Decode (1 session, prose) | 273.5 tok/s |
| Decode (1 session, structured) | 488.8 tok/s |
| Decode (1 session, JSON) | 310.8 tok/s |
| Concurrency aggregate (C=2) | 641.4 tok/s |
| Cold prefill (8K / 32K / 64K / 128K) | 18,432 / 17,364 / 16,886 / 16,379 tok/s |
| 128K needle retrieval | PASS |
| SparkDash Quality v2 | 96.7% |
| SparkDash Tool Eval | 92/100 |
| RealMark (C=1,2,4) | 3,026.2 (B+) |
| BusinessMark Light (6 tasks) | 96.53% (5/6 passed, 0 API errors) |

Catalog: [adaptaisystems.com/recipes](https://adaptaisystems.com/recipes/)
