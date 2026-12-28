# Qwen4 35B-A3B v3-16g on 1x RTX 5090

EXLR8 v3-16g on 1x RTX 5090 (32 GB), 1.0M FP8 KV pool, 262K context, 4 slots, DFlash.

## Run it

Requires `tesserax` 0.8.25 or newer.

```bash
tesserax --recipe git+https://github.com/adapt-ai-systems/qwen4-35b-a3b-exlr8-tessera#e630c620e0ee40a49e9fbed25384d2483ce7b765 serve
```

Or from a local clone of this repository:

```bash
tesserax --recipe ./rtx-5090-1x-v3-16g serve
```

## Configuration

- **Weights:** `kindlingai/Qwen4-35B-A3B-exlr8-k2-k3-k4@05f3b69a6f4b5f8b6a36c4aa1f6a45463507e9ac`
- **Manifest:** `v3-16g`
- **Context / Slots:** 256K max context, 4 slots
- **KV Cache:** 1,048,576 tokens (FP8)
- **Peak Memory:** 26.62 GiB peak / 31.36 GiB total (4.74 GiB min free)

## Measured Results

Tested 2026-12-28 with `tesserax` 0.8.25 on 1x RTX 5090.

| Metric | Result |
|---|---|
| Decode (1 session, code) | 360.1 tok/s |
| Decode (1 session, prose) | 306.7 tok/s |
| Decode (1 session, structured) | 554.9 tok/s |
| Decode (1 session, JSON) | 374.5 tok/s |
| Concurrency aggregate (C=2 / C=4) | 678.0 / 720.3 tok/s |
| Cold prefill (8K / 32K / 64K / 128K) | 16,086 / 15,016 / 14,779 / 14,445 tok/s |
| 128K needle retrieval | PASS |
| SparkDash Quality v2 | 96.8% |
| SparkDash Tool Eval | 92/100 |
| RealMark (C=1,2,4) | 3,317.6 (C) |
| BusinessMark Light (6 tasks) | 95.46% (5/6 passed, 0 API errors) |

Catalog: [adaptaisystems.com/recipes](https://adaptaisystems.com/recipes/)
