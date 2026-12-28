# Qwen4 35B-A3B v3-24g on 1x RTX 5090

EXLR8 v3-24g on 1x RTX 5090 (32 GB), 768K FP8 KV pool, 262K context, 4 slots, DFlash.

## Run it

Requires `tesserax` 0.8.25 or newer.

```bash
tesserax --recipe git+https://github.com/adapt-ai-systems/qwen4-35b-a3b-exlr8-tessera#d6abdc3c177a4d81273e1d659ffe5f5c161b215e serve
```

Or from a local clone of this repository:

```bash
tesserax --recipe ./rtx-5090-1x-v3-24g serve
```

## Configuration

- **Weights:** `kindlingai/Qwen4-35B-A3B-exlr8-k2-k3-k4@05f3b69a6f4b5f8b6a36c4aa1f6a45463507e9ac`
- **Manifest:** `v3-24g`
- **Context / Slots:** 256K max context, 4 slots
- **KV Cache:** 786,432 tokens (FP8)
- **Peak Memory:** 28.38 GiB peak / 31.36 GiB total (2.98 GiB min free)

## Measured Results

Tested 2026-12-28 with `tesserax` 0.8.25 on 1x RTX 5090.

| Metric | Result |
|---|---|
| Decode (1 session, code) | 352.2 tok/s |
| Decode (1 session, prose) | 286.6 tok/s |
| Decode (1 session, structured) | 480.0 tok/s |
| Decode (1 session, JSON) | 305.5 tok/s |
| Concurrency aggregate (C=2 / C=4) | 646.5 / 660.2 tok/s |
| Cold prefill (8K / 32K / 64K / 128K) | 15,478 / 14,714 / 14,698 / 14,428 tok/s |
| 128K needle retrieval | PASS |
| SparkDash Quality v2 | 96.8% |
| SparkDash Tool Eval | 92/100 |
| RealMark (C=1,2,4) | 3,235.1 (A-) |
| BusinessMark Light (6 tasks) | 92.65% (5/6 passed, 0 API errors) |

Catalog: [adaptaisystems.com/recipes](https://adaptaisystems.com/recipes/)
