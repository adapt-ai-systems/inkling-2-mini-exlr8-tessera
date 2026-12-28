# Inkling 2 Mini Recipes for Tessera

Inkling-2-Mini EXLR8 bit225 on 1x NVIDIA RTX 5090 (32 GB) with Tessera, adaptive DFlash and 1M FP8 KV context.

**Track:** Official-Aligned + Tuned | **Catalog:** [adaptaisystems.com/recipes](https://adaptaisystems.com/recipes/) | **Engine:** [Tessera](https://github.com/kindlingai/tessera)

Each recipe pins its Hugging Face weights to an exact 40-character commit SHA and declares its verified KV cache and memory budget.

## Measured Speed

| Hardware | Variant | 1 Session (Code / Struct) | Multi-Session | Prefill (32K) | Context | Peak Memory |
|---|---|---:|---:|---:|---:|---:|
| 1x RTX 5090 | [bit225](rtx-5090-1x/) | **363.8** / 368.8 | **554.4** (C=4) | **16,003** | 1M | 29.3 GiB |

Speeds are tokens/sec measured on Adapt AI Systems hardware. A hyphen (`-`) means not measured yet.

## Run a Recipe

Install Tessera first:

```bash
curl -LsSf https://tessera.kindlingai.dev/install | sh
```

### 1x RTX 5090: Inkling 2 Mini bit225

EXLR8 bit225 on 1x RTX 5090 (32 GB), MXFP8 weights, 1.05M FP8 KV pool, 1M context, 4 slots, adaptive DFlash.

```bash
tesserax --recipe git+https://github.com/adapt-ai-systems/inkling-2-mini-exlr8-tessera#681a0e7639a12ef117eee3549fa4734bd30c5bad serve
```

Tested 2026-12-09 (`tesserax` >= 0.6.6). Full breakdown: [rtx-5090-1x/README.md](rtx-5090-1x/README.md)

## Connect Any OpenAI-Compatible Client

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "inkling-2-mini", "messages": [{"role": "user", "content": "Hello!"}]}'
```

## Evaluation & Quality Receipts

| Variant | Quality v2 | Tool Eval | RealMark | BusinessMark | 128K Needle |
|---|---:|---:|---:|---:|---|
| 1x RTX 5090 (bit225) | 95.5% | 85/100 | - | - | PASS |

## Links

- All Adapt AI Systems recipes and numbers: [adaptaisystems.com/recipes](https://adaptaisystems.com/recipes/)
- Tessera inference engine: [github.com/kindlingai/tessera](https://github.com/kindlingai/tessera)
- Open EXLR8 weights: [huggingface.co/kindlingai](https://huggingface.co/kindlingai)

## License

Recipe files and documentation are Apache-2.0 (see [LICENSE](LICENSE)). Model weights follow the upstream license (See Hugging Face model card).
