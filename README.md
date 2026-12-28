# Qwen4 35B-A3B Recipes for Tessera

Qwen4-35B-A3B EXLR8 v3 on 2x DGX Spark and 1x RTX 5090 with Tessera and DFlash speculative decoding.

**Track:** Official-Aligned + Tuned | **Catalog:** [adaptaisystems.com/recipes](https://adaptaisystems.com/recipes/) | **Engine:** [Tessera](https://github.com/kindlingai/tessera)

Each recipe pins its Hugging Face weights to an exact 40-character commit SHA and declares its verified KV cache and memory budget.

## Measured Speed

| Hardware | Variant | 1 Session (Code / Struct) | Multi-Session | Prefill (32K) | Context | Peak Memory |
|---|---|---:|---:|---:|---:|---:|
| 2x DGX Spark | [v3-48g](dgx-spark-2x-v3-48g/) | **143.9** / 171.2 | **560.6** (C=8) | **8,600** | 1M | 107.8 GiB |
| 1x RTX 5090 | [v3-32g](rtx-5090-1x-v3-32g/) | **324.6** / 488.8 | **641.4** (C=2) | **17,364** | 256K | 29.6 GiB |
| 1x RTX 5090 | [v3-24g](rtx-5090-1x-v3-24g/) | **352.2** / 480.0 | **660.2** (C=4) | **14,714** | 256K | 28.4 GiB |
| 1x RTX 5090 | [v3-16g](rtx-5090-1x-v3-16g/) | **360.1** / 554.9 | **720.3** (C=4) | **15,016** | 256K | 26.6 GiB |

Speeds are tokens/sec measured on Adapt AI Systems hardware. A hyphen (`-`) means not measured yet.

## Run a Recipe

Install Tessera first:

```bash
curl -LsSf https://tessera.kindlingai.dev/install | sh
```

### 2x DGX Spark: Qwen4 35B-A3B v3-48g

EXLR8 v3-48g across 2x DGX Spark (TP=2, MXFP8), 12.0M FP8 KV pool, 1M context, 16 slots, DFlash.

```bash
# On each of the 2 DGX Spark nodes (start worker ranks first, rank 0 last):
tesserax --recipe git+https://github.com/adapt-ai-systems/qwen4-35b-a3b-exlr8-tessera#31cd5bd0b151d9b1c2e743c2af8246090d38fdf3 serve --rank <0..1> --ranks 2 --peers "$PEERS" --verbs "$VERBS"
```

Tested 2026-12-28 (`tesserax` >= 0.8.25). Full breakdown: [dgx-spark-2x-v3-48g/README.md](dgx-spark-2x-v3-48g/README.md)

### 1x RTX 5090: Qwen4 35B-A3B v3-32g

EXLR8 v3-32g on 1x RTX 5090 (32 GB), MXFP8 weights, 384K FP8 KV pool, 262K context, 2 slots, DFlash.

```bash
tesserax --recipe git+https://github.com/adapt-ai-systems/qwen4-35b-a3b-exlr8-tessera#a4b59e34c397966432e2294bed55bc6901e98f1f serve
```

Tested 2026-12-28 (`tesserax` >= 0.8.25). Full breakdown: [rtx-5090-1x-v3-32g/README.md](rtx-5090-1x-v3-32g/README.md)

### 1x RTX 5090: Qwen4 35B-A3B v3-24g

EXLR8 v3-24g on 1x RTX 5090 (32 GB), 768K FP8 KV pool, 262K context, 4 slots, DFlash.

```bash
tesserax --recipe git+https://github.com/adapt-ai-systems/qwen4-35b-a3b-exlr8-tessera#d6abdc3c177a4d81273e1d659ffe5f5c161b215e serve
```

Tested 2026-12-28 (`tesserax` >= 0.8.25). Full breakdown: [rtx-5090-1x-v3-24g/README.md](rtx-5090-1x-v3-24g/README.md)

### 1x RTX 5090: Qwen4 35B-A3B v3-16g

EXLR8 v3-16g on 1x RTX 5090 (32 GB), 1.0M FP8 KV pool, 262K context, 4 slots, DFlash.

```bash
tesserax --recipe git+https://github.com/adapt-ai-systems/qwen4-35b-a3b-exlr8-tessera#e630c620e0ee40a49e9fbed25384d2483ce7b765 serve
```

Tested 2026-12-28 (`tesserax` >= 0.8.25). Full breakdown: [rtx-5090-1x-v3-16g/README.md](rtx-5090-1x-v3-16g/README.md)

## Connect Any OpenAI-Compatible Client

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "qwen4-35b-a3b", "messages": [{"role": "user", "content": "Hello!"}]}'
```

## Evaluation & Quality Receipts

| Variant | Quality v2 | Tool Eval | RealMark | BusinessMark | 128K Needle |
|---|---:|---:|---:|---:|---|
| 2x DGX Spark (v3-48g) | 96.7% | 95/100 | 2,099.1 (B+) | 78.04% (Light (6 tasks)) | PASS |
| 1x RTX 5090 (v3-32g) | 96.7% | 92/100 | 3,026.2 (B+) | 96.53% (Light (6 tasks)) | PASS |
| 1x RTX 5090 (v3-24g) | 96.8% | 92/100 | 3,235.1 (A-) | 92.65% (Light (6 tasks)) | PASS |
| 1x RTX 5090 (v3-16g) | 96.8% | 92/100 | 3,317.6 (C) | 95.46% (Light (6 tasks)) | PASS |

## Links

- All Adapt AI Systems recipes and numbers: [adaptaisystems.com/recipes](https://adaptaisystems.com/recipes/)
- Tessera inference engine: [github.com/kindlingai/tessera](https://github.com/kindlingai/tessera)
- Open EXLR8 weights: [huggingface.co/kindlingai](https://huggingface.co/kindlingai)

## License

Recipe files and documentation are Apache-2.0 (see [LICENSE](LICENSE)). Model weights follow the upstream license (Apache-2.0).
