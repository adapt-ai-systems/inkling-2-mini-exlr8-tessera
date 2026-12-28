# Inkling 2 Mini bit225 on 1x RTX 5090

EXLR8 bit225 on 1x RTX 5090 (32 GB), MXFP8 weights, 1.05M FP8 KV pool, 1M context, 4 slots, adaptive DFlash.

## Run it

Requires `tesserax` 0.6.6 or newer.

```bash
tesserax --recipe git+https://github.com/adapt-ai-systems/inkling-2-mini-exlr8-tessera#681a0e7639a12ef117eee3549fa4734bd30c5bad serve
```

Or from a local clone of this repository:

```bash
tesserax --recipe ./rtx-5090-1x serve
```

## Configuration

- **Weights:** `kindlingai/inkling-2-mini-exlr8-bit225@13a7cf934dfa21be1c3bc897c76a3bc967bee98f`
- **Manifest:** `bit225`
- **Context / Slots:** 1M max context, 4 slots
- **KV Cache:** 1,048,576 tokens (FP8)
- **Peak Memory:** 29.34 GiB peak / 31.84 GiB total (2.02 GiB min free GPU VRAM)

## Measured Results

Tested 2026-12-09 with `tesserax` 0.6.6 on 1x RTX 5090.

| Metric | Result |
|---|---|
| Decode (1 session, code) | 363.8 tok/s |
| Decode (1 session, prose) | 167.7 tok/s |
| Decode (1 session, structured) | 368.8 tok/s |
| Decode (1 session, JSON) | 186.3 tok/s |
| Concurrency aggregate (C=2 / C=4) | 539.5 / 554.4 tok/s |
| Cold prefill (8K / 32K / 64K / 128K) | 17,785 / 16,003 / 13,674 / 12,206 tok/s |
| 128K needle retrieval | PASS |
| SparkDash Quality v2 | 95.5% |
| SparkDash Tool Eval | 85/100 |

Catalog: [adaptaisystems.com/recipes](https://adaptaisystems.com/recipes/)
