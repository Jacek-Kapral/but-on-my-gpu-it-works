# Phase 1: vLLM serving on the RX 9070 XT

Verified: 2026-12-17

## Setup

- Engine: vLLM 0.35.0, official image `vllm/vllm-openai-rocm`, pinned by digest
  `sha256:6735b43d690efc66934ccd55485913b68350de626b832b07cd27f53763256ea7`
  (resolved from the `latest` tag at pull time)
- Run with `apps/vllm/compose.yaml`, settings in `.env` (template: `.env.example`)
- Only the discrete GPU is passed to the container (ADR 0002); the API listens on localhost only
- Attention backend selected automatically (seen with Qwen3-0.6B): `TRITON_ATTN`
- Hugging Face read-only token passed via `.env`, never committed

## Results

| Model | max-model-len | Outcome |
|---|---|---|
| Qwen3-0.6B | default | works; cold start about 2 min (download, compile, warmup); English fine, Polish poor |
| Qwen3-4B | default (40960) | fails at startup: KV cache needs 5.62 GiB, only 3.08 GiB available |
| Qwen3-4B | 8192 | works; healthy after 107 s (weights already downloaded) |

Engine initialization for Qwen3-4B (profile, KV cache, warmup): 36.8 s on the first
start, 7.8 s on a later start once the compile cache volume was populated.

## KV cache budget

The KV cache is a shared token budget for all concurrent requests. Cost per token
for Qwen3-4B (bf16): about 144 KiB (verified: 3.38 GiB / 24,576 tokens in the vLLM log).
With the default context of 40960 one full-length request needs 5.62 GiB, but only
3.08 GiB were left after weights, activations and graphs (vLLM estimated a maximum
of about 22k tokens). Lowering `MAX_MODEL_LEN` to 8192 fixed it.

- KV cache at `MAX_MODEL_LEN=8192`: 24,576 tokens (384 blocks, 3.38 GiB)
- Maximum concurrency at 8,192 tokens per request: 3.0x
- VRAM used with the server running: 12.33 GiB of 15.92 GiB (vLLM stopped: 0.16 GiB)

### VRAM breakdown (Qwen3-4B, bf16, `MAX_MODEL_LEN=8192`)

| Component | Size |
|---|---|
| Weights and other non-Torch memory | 7.89 GiB |
| Peak activations | 0.23 GiB |
| CUDA graphs | 3.97 GiB |
| KV cache | 3.38 GiB |

CUDA graphs take almost as much memory as the KV cache. This is the main tuning
lever to test later (e.g. `--enforce-eager` trades speed for memory).

## Metrics available at `/metrics`

TTFT (`vllm:time_to_first_token_seconds`), inter-token latency, end-to-end latency,
queue time, running/waiting requests, KV cache usage, admission rejections,
request success counter, plus HTTP request counters with status codes.
SLI mapping: planned in `docs/slo.md`.

## Observations

- Qwen3 emits its reasoning inside the answer (`<think>`) unless a reasoning parser
  is configured or thinking is disabled per request.
- Warnings seen at startup that did not prevent it: `queue-intercept` fallback,
  `lm_head skinny-GEMM guard`.
- `/v1/systemone` and `/v1/decisions` are standard vLLM structured-decision endpoints.
- The anonymous-request warning from Hugging Face disappeared after setting `HF_TOKEN`.
- Idle desktop session costs almost no VRAM: 0.16 GiB of 15.92 GiB used with vLLM
  stopped, so moving the display to the iGPU is not worth it.

## Open items

- Is `seccomp=unconfined` required? (ADR 0002)
- Can `--device` use the stable `/dev/dri/by-path/...` symlink?
- Measure single-stream generation speed and time to healthy with a warm cache.
- Test `--enforce-eager` (memory saved by CUDA graphs vs. speed lost).
- Baseline load test (TTFT/ITL under concurrency) in `loadtest/`.
