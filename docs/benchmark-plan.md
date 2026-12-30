# Benchmark plan for Claude Code

You are running on an NVIDIA DGX Spark. Work through this plan and finish with `bench/RESULTS.md`. The numbers set real design choices for sparkmaxxer, a job runner that keeps a DGX Spark busy with open-weight models overnight, so an honest bad number is worth more than a good-looking one. The design is in [design.md](design.md).

Questions to answer:

1. How long does a model take to load, and does the loader setting matter?
2. How many sessions should run at once, for short and long context?
3. Does speculative decoding still help with many sessions?
4. How long does a model swap take, and can two models stay loaded together?
5. Does OpenCode or Codex work better with the chosen model?

## Rules

- **No system changes.** No sudo, and no changes to the OS, kernel, drivers or Docker settings. If a step needs one, write it down and ask.
- **Touch only what you started.** Name every container `sparkmaxxer-*`. If something else is using the GPU or port 8000, stop and ask.
- **Ask before downloading.** List every model and image with its size and the free disk space, then get one yes for the list.
- **Keep servers private.** Publish ports on `127.0.0.1` only.
- **No secrets in the repo**, in logs or in agent containers. If a model needs a Hugging Face token, ask the owner to log in.
- **Protect memory.** The CPU and GPU share 128 GB. Start vLLM at `--gpu-memory-utilization 0.70`. If available system memory falls below 8 GB, stop the server and lower the setting.
- **Don't hide failures.** Record crashes, timeouts and failed requests. After two failed fixes for the same problem, record it and move on to a phase that doesn't depend on it.
- **Check before trusting this file.** Commands here come from published docs and haven't been run on this machine. Check flags with `--help` in the image you use, and record any change.

## Phase 0: Preflight

Save to `bench/results/environment.json`: date, OS, kernel, driver and CUDA versions, total and available memory, free disk, Docker version, running containers, GPU processes and architecture.

Confirm a container can see the GPU. Note anything else running that could skew results.

Then create:

```
bench/
  run.sh          one entry point, one subcommand per phase
  config.toml     models, image tags, context sizes, session counts
  prompts/        realistic coding prompts, JSONL
  tasks/          harness tasks
  results/        raw JSON, one file per run
  RESULTS.md      the report
```

Make every phase safe to rerun and able to skip finished runs. Work on a branch and commit after each phase. Ask before the first push. This repo is public, so check the results for hostnames, usernames, IP addresses and home folder paths first. When the report is done, open a PR that closes the benchmark issue, #2.

## Phase 1: Serve the first model

Model: `nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4`

Source: https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4 (see the DGX Spark section)

Start without speculative decoding, so there is a clean baseline:

```bash
docker run -d --name sparkmaxxer-vllm \
  --gpus all --ipc=host \
  -p 127.0.0.1:8000:8000 \
  -v "$HOME/.cache/huggingface:/root/.cache/huggingface" \
  vllm/vllm-openai:v0.27.1 \
  --model nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4 \
  --moe-backend marlin \
  --kv-cache-dtype fp8 \
  --mamba-backend flashinfer \
  --mamba-cache-mode align \
  --enable-prefix-caching \
  --gpu-memory-utilization 0.70 \
  --max-model-len 131072 \
  --reasoning-parser nemotron_v3 \
  --tool-call-parser qwen3_coder \
  --enable-auto-tool-choice
```

The model page uses 0.85 for memory and the full 1M context. This plan starts lower because the machine is shared with you.

If that image fails on the Spark, check NVIDIA's own vLLM container next. Ask before using a community image.

**Pass:** one chat request and one tool call both return valid responses. Record the image digest and model revision, and use the same ones throughout.

## Phase 2: Load time

Measure from container start to the first successful one-token completion. A passing health check alone doesn't count.

| Loader | File cache | Runs |
|---|---|---|
| Default | Cold | 3 |
| Default | Warm | 3 |
| `--load-format fastsafetensors` | Cold | 3 |
| `--load-format fastsafetensors` | Warm | 3 |

- For a cold run, drop the model files from the page cache without root, for example with `dd if=FILE iflag=nocache count=0` on each file. Confirm that it worked. If it didn't, label the run "warm".
- From the logs, split the total into weight loading, compilation and everything else.
- If the image lacks `fastsafetensors`, build a small image on top of it and record that.

Use the faster loader from here on.

## Phase 3: Sessions at once

Use `vllm bench serve` from inside the server container.

| Shape | Input tokens | Output tokens | Stands for |
|---|---|---|---|
| Short | 1,000 | 500 | Tagging, classification |
| Medium | 16,000 | 1,000 | A small code fix |
| Long | 64,000 | 1,000 | Late in a coding session |

Run each shape at 1, 4, 8 and 16 sessions:

```bash
docker exec sparkmaxxer-vllm vllm bench serve \
  --model nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4 \
  --dataset-name random \
  --random-input-len 16000 --random-output-len 1000 \
  --ignore-eos \
  --max-concurrency 8 --num-prompts 32 \
  --seed 801 \
  --percentile-metrics ttft,tpot,itl,e2el \
  --save-result --result-dir /tmp/bench
```

- Send at least four prompts per session, and never fewer than eight.
- Use a different seed for every run, so the prefix cache doesn't make results look better than they are.
- Do one throwaway run after each server start.
- Repeat each combination three times. Report the middle value and the range.
- Record total output tokens/s, tokens/s per session, time to first token, failed requests, peak memory, and any requests the server paused for lack of memory.
- If 16 is still clearly improving, try 32.

## Phase 4: Speculative decoding

Random tokens can't test this, because the helper model has nothing predictable to guess. Write 40 or more varied, realistic coding prompts in `bench/prompts/`, then use them for both sides.

Compare off and on at 1, 4, 8 and 16 sessions. To turn it on, add:

```
--speculative_config.model nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4-DSpark
--speculative_config.num_speculative_tokens 3
```

Record the share of guesses accepted, if the server reports it, and the extra memory used.

## Phase 5: A second model

Use Gemma 4 26B-A4B. Find the current official model page and its Spark instructions, and record the source.

1. Repeat Phase 3 with the medium shape only.
2. Time a full swap in each direction: stop one model, start the other, first token back.
3. Try keeping both loaded, with memory split between them. If they fit, run the medium shape on both at once and compare the total with one model alone.

Stop at the first sign of memory trouble. "They don't fit" is a valid result.

## Phase 6: OpenCode and Codex

This is a small check of which harness works with this model. It isn't a ranking.

- Build one container image with both harnesses at pinned versions, plus the test tools.
- Run agents on a Docker network marked `internal`, shared only with the model server. Confirm they can't reach the internet or the home network. Give them no secrets and no host mounts.
- Create a small Python repo in `bench/tasks/` with five tasks: a bug fix, a small feature, a refactor, a change across several files, and one task that is already done and needs no change.
- Write hidden tests for each and keep them outside the agent container. Check that they fail before a correct change and pass after it. For the no-change task, check that nothing was edited.
- Run each task three times per harness, one at a time, from a clean copy, with a 20-minute limit. That is 30 runs.
- Use the same model settings for both. OpenCode uses the Chat Completions API and Codex uses the Responses API, so confirm the server handles tool calls on both before starting.

Record pass or fail, time, tokens used, and why each failure happened. Separate setup faults from poor work by the model.

Then run the better harness on four tasks at once, to compare real agent work with Phase 3.

## Phase 7: Report

Write `bench/RESULTS.md`, one or two pages, for someone who wasn't here:

1. The answers to the five questions, each with its number.
2. One table per phase.
3. Recommended settings for sparkmaxxer.
4. What failed, what was skipped, and anything that makes a number doubtful.
5. The exact commands to reproduce it.

Use these starting rules for the recommendations, and say so if the data suggests better ones:

| Decision | Rule |
|---|---|
| Session limit, per shape | The highest count with no failures or paused requests, where total output rose at least 10% over the previous step |
| Speculative decoding | On, only if total output improves at the chosen session limit |
| Grouping work by model | Keep it simple if a swap takes under 1 minute. Matters a lot above 5 minutes |
| Second model | Keep it loaded only if both fit with 8 GB to spare and total output doesn't drop |
| Harness | The one with more passes. If they are within two runs of each other, choose OpenCode |

Report measured numbers only. Don't fill gaps with published ones.

When you finish, stop every `sparkmaxxer-*` container, leave the downloaded models in place, and list the disk space they use.
