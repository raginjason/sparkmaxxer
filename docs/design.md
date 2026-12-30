# sparkmaxxer design

Dec 30, 2026

sparkmaxxer gives an NVIDIA DGX Spark a to-do list and works through it unattended. A Spark has the memory to fit large models, but limited memory bandwidth means it writes slowly on them, especially dense ones. That makes live use frustrating and the machine easy to leave idle. This gives it work nobody has to watch. The aim is more use from hardware already paid for, not cheaper tokens.

**Example:** label a GitHub issue `spark` in the evening. The runner picks it up, a model on the Spark writes a fix in a throwaway container, and the repo’s tests run. By morning there’s a draft PR to review, or a note on why there isn’t.

GitHub issues are the first milestone because they’re the most straightforward job, not because they’re the point. Once the loop works, it takes on other slow work, such as designing 20 versions of a 3D-printed part and keeping the best one that meets its dimensions.

This is a proposal: nothing is built.

## Roadmap

| Stage | Scope |
| --- | --- |
| Version one | GitHub issue to draft PR: several issues at once, one attempt each, one model, item keys, containers, event log, local report, one compose file |
| Next | 3D print design, with connections, several attempts and the judge |
| Then | First non-code job, on a public dataset. Review by a second model, approvals, open-ended tasks |
| Later | Model routing, fine-tunes, other GPU jobs |

## Design rules

- **The Spark earns its keep.** All model work runs on it, using open-weight models chosen by whoever runs it. Jobs may use hosted tools.
- **Many small jobs at once, not one big one.** Total output per night counts, not the speed of one stream. [GPUwerk’s Spark tests](https://gpuwerk.com/dgx-spark/guides/best-models-2026/) took gpt-oss-120b from 55 tokens/s alone to 130 across 16 requests, and Gemma 4 26B-A4B from 30 to 285.
- **Portable.** Only the model side may require a Spark.
- **Two-way doors run, one-way doors wait.** See [Security](#security).
- **The runner never merges or approves a PR.**
- **Job logic is code.** Config holds values, never logic.
- **Not a workflow engine.** Each job has one fan-out and one fan-in. Jobs never start, wait for or depend on each other. Ordered steps go inside one job, and real pipelines go to Prefect or Temporal.
- **Build with what fits,** not what’s familiar.

## Architecture

```mermaid
flowchart TD
  S["GitHub and other services"] <-->|through adapters| O
  subgraph H["Container host"]
    O["Orchestrator<br/>main loop, queue, job classes, adapters<br/>holds the secrets and the Docker socket"]
    O --> W1["Worker<br/>an agent, such as OpenCode"]
    O --> W2["Worker<br/>a batch of prompts"]
    O --> W3["Worker<br/>a plain script"]
  end
  subgraph D["DGX Spark"]
    L["llama-swap<br/>one address for all models"]
    L --> M1["Loaded model<br/>served by vLLM or llama.cpp"]
    L -.-> M2["Other models<br/>swapped in when needed"]
  end
  W1 --> L
  W2 --> L
  W3 --> L
```

- **Hardware:** the Spark has 128 GB of unified memory at 273 GB/s and is ARM64. The container host is any always-on machine that runs containers.
- **Benchmarks on this Spark decide.** Load times, speeds and session counts quoted here are other people’s results, and only a starting point. Setup measures each one, and the measured number sets the design. If an 80B model takes 10 minutes to load here, the runner plans for 10 minutes, whatever anyone else reports.
- **Model loading:** slow loads may be a setting, not a limit. [Spark owners](https://forums.developer.nvidia.com/t/very-slow-mmap-on-dgx-spark-that-affects-model-loading-questions-to-nvidia/349886) cut an 80B model in vLLM from about 9 minutes to 24 seconds with the fastsafetensors loader. The runner loads a model and waits until it’s ready before starting a job. llama-swap’s [120-second start timeout](https://raw.githubusercontent.com/mostlygeek/llama-swap/main/docs/config.example.yaml) must be raised if loads here take longer.
- **Speculative decoding:** a small helper drafts tokens for the main model to check. [One owner](https://forums.developer.nvidia.com/t/measured-inference-benchmarks-on-a-single-dgx-spark-same-harness-across-ollama-llama-cpp-and-vllm-notes-data-published/379766) got 81% more speed on a single stream. The gain with many sessions is unknown, so measure it during setup.
- **Workers** start through a small interface: Docker now, Kubernetes possible later.

## Jobs

Every job follows the same path, whatever the work is:

| Stage | GitHub issue | 3D print design |
| --- | --- | --- |
| Feed | Finds issues labeled `spark`, one item per issue | Finds requests for a part, one item per part |
| Queue | The main loop picks the next ready item. Work for the loaded model goes first | Same |
| Attempt | A coding agent writes a patch, one attempt in version one | A worker models it in SolidCraft, many versions of the same part |
| Check | The repo’s own tests and checks | The required dimensions |
| Judge (optional) | Picks one winner when several attempts pass | Same |
| Publish | The adapter opens a draft PR | The winning design is saved |

A job class is a folder: `job.toml` (connections, allowed models, default model, time limit) plus code for feed, run, check and publish. Adapters are the only code that talks to outside services, and the runner works with none installed.

Each job class defines its own check and what counts as success. The runner runs the check, publishes only what passes, and logs the outcome.

- **Loop:** runs continuously and sleeps when the queue is empty. Each feed polls on its own interval, such as every 15 minutes for GitHub.
- **Order:** work for the loaded model goes first, until it runs out or another item has waited too long. Items run in parallel up to a session limit set for each model, because a batch shares each read of the model’s weights. Memory for each session’s context sets that limit. A speed test during setup sets the starting number. Keep it at 1 while debugging. Published tests ran 8 to 16 short requests at once, and long coding sessions will fit fewer.
- **Keys:** a stable key keeps the same work from being queued twice. For GitHub, that’s the issue number plus the owner’s latest comment or review request, so answering the runner’s question queues the issue again.
- **State:** SQLite tracks each item as new, working, published, skipped or failed. The source system wins any disagreement. Repeated failures are set aside and reported.
- **Recovery:** on restart, leftover workers are stopped and their items requeued. The runner checks for an existing PR before opening one. If the Spark is off, the queue waits.
- **Attempts:** one by default. A label such as `spark:5` asks for more, and the runner can add some when idle. If none pass, nothing is published. Losing attempts are kept and linked.
- **Judge:** the job’s own check decides first. Then a different model from the author picks among the attempts that passed, because a model shares its own blind spots. Judging waits until that model is next loaded, so it forces no extra swap. With the judge off, a simple rule ranks them.
- **Event log:** what was made, when, by which model, and what happened to it.
- **Back-pressure:** an optional limit when results pile up unused.

## Security

Everything runs in containers. The orchestrator is trusted: it holds the secrets and the Docker socket, which is effectively root on the host. Workers get no secrets, socket or host mounts, and are thrown away afterward.

- **Image:** the job class’s own, else the repo’s `devcontainer.json`, else a default. The runner refuses devcontainer settings that mount host folders or run host commands.
- **Setup:** the repo is cloned outside the container and dependencies install with normal network access, before the worker starts.
- **Work:** the worker can use the internet, including package registries. On the local network it reaches only llama-swap and the runner’s own tool endpoint.
- **Private repos:** version one takes public repos only, so there’s no private code to leak. Before any private repo is allowed, the worker’s internet access, registries included, must close once setup ends.
- **Hand-off:** the worker returns data, such as a patch. The runner applies it to a clean clone the worker never touched. Tests run in a container.

| Two-way: runs and is logged | One-way: waits for approval |
| --- | --- |
| Branches, new designs, page edits, moves and archiving | Permanent deletes, messages to people, publishing, spending money, changes to CI files |
| Comments and draft PRs on the owner’s repos | Comments and PRs on anyone else’s repos |

A change is two-way only if the runner can undo it. Undo works by item and skips anything changed since. Until approvals are built, one-way actions are skipped and reported. A push can start CI with the repo’s secrets, which can’t be undone. So version one skips changes to CI files and takes only repos whose CI has no secrets.

## Version one: GitHub issues

- **Feed:** open issues labeled `spark`. An unclear issue gets a question, and the runner moves on. The worker reads only issues and comments the owner wrote, so strangers can’t give it instructions.
- **Run:** OpenCode first, replaceable. Each harness is a small wrapper that takes a repo and a task and returns a patch, so trying another is a one-line setting. vLLM documents setups for [Codex](https://docs.vllm.ai/en/stable/serving/integrations/codex/) and [Claude Code](https://docs.vllm.ai/en/v0.35.0/serving/integrations/claude_code/), untested here.
- **Check:** the repo’s own tests. CI runs after the push and gates the merge.
- **Publish:** a draft PR with “Closes #N” and a label such as `author:<model>`. It never force-pushes or pushes to the default branch. The runner uses its own bot account, with access only to the repos it works on, so it can’t reach anything else the owner’s account can.
- **Follow-up:** a fresh session reads the issue, PR, diff, review comments and “Notes for the next run” in the PR description, which cover the plan, decisions, what was dropped and what’s open.
- **Review:** human review is on everywhere. Later, a well-tested repo can turn it off and let its own automation merge. It then gets regular PRs, because GitHub won’t merge drafts.
- **Report:** written locally. Lists what ran, failed or was skipped, with links and anything waiting on a decision.

## After version one

- **Code review:** always by a different model from the author. One comment, updated as the PR changes.
- **Other jobs:** 3D print designs through SolidCraft come next, checked against the required dimensions. The first non-code job follows, on a public dataset. Others are Notion cleanup, photo tagging, transcripts and model comparisons.
- **Open-ended tasks (proposed):** a short brief gives the goal, what may be read, where the result goes and the limits. The worker returns proposed changes, and code checks them against the brief and skips any whose target has changed.
- **Routing:** a label such as `model:<name>` wins, then a small model classifies the item, then the job class’s default applies. The classifier needs about 100 to 300 labels per question, which the event log collects. The log only shows how the chosen model did, so comparing models means running the same issues through several.
- **Sign-in:** a token pasted once, or a helper command that does the OAuth sign-in once and saves the refresh token. The runner never starts a sign-in. If a connection is missing or expired, the job is skipped and reported.
- **Connections:** a job names what it needs, and each install maps that name to a tool. Types are `mcp` and `cli`. Calls go through the runner, which holds the secret and applies the door rules. A local tool uses `command` instead of `url`.

```toml
[connections.cad]
type = "mcp"
url = "https://<your SolidCraft server>"
secret = "solidcraft"  # a name, never the value
```

## Example models

Not a commitment. Start from a benchmark built on fresh issues, such as [SWE-rebench](https://swe-rebench.com/), then judge by the event log. OpenAI [stopped reporting SWE-bench Verified](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) over flawed tests and answers leaking into training. Speeds come from individual Spark owners.

| Model | Why try it | Size and speed |
| --- | --- | --- |
| [Mistral 5 Nano](https://www.tomshardware.com/tech-industry/artificial-intelligence/mistral-5-flash-vies-for-the-crown-as-top-open-ai-model-outside-china-with-nvidias-help-smaller-95b-nano-fits-on-a-single-h100-and-beats-mistrals-own-1t-flagship) (95B, mixture of experts) | Released this month, largest one here that is new | 63 GB, Spark speed not found. Needs an unofficial patch, and the license limits some commercial use |
| [Nemotron 3.5 Lightning](https://kevinwelter.com/en/blog/beste-modelle-dgx-spark) (NVIDIA) | Fast, and passed one owner’s agent test | 18 GB, about 80 tokens/s alone |
| [Gemma 4 26B-A4B](https://gpuwerk.com/dgx-spark/guides/best-models-2026/) (Google) | Gains the most from parallel work | 30 tokens/s alone, 285 across 16 requests |
| [Qwen4-35B-A3B](https://gpuwerk.com/dgx-spark/guides/best-models-2026/) (Alibaba) | Solves 29.7% on the current SWE-rebench board | 64 tokens/s alone, 199 across 16 requests |
| [gpt-oss-120b](https://gpuwerk.com/dgx-spark/guides/best-models-2026/) (OpenAI, August 2025) | Older baseline for the others to beat | 65 GB, 55 tokens/s alone, 130 across 16 requests |

## Open questions

**Before version one**

- Which repo goes first?
- On this Spark, how long does a model swap take, and how many sessions fit at once?
- Which vLLM version works with OpenCode and the chosen model, and does Codex do better on the same few tasks?
- Where are secrets stored, on both Mac and Linux?

**Later**

- Which public dataset does the first non-code job use, and for what task? Proposed: one with known answers, so code can score the results.
- How are tasks added and changes approved? Proposed: a command-line tool, with other front ends optional.
- How are MCP tools sorted into two-way and one-way? Proposed: unsorted tools count as one-way.
- What are the limits on attempts, waiting and undo history?
- How do non-LLM jobs run on the Spark? Proposed: small models as servers under llama-swap. Fine-tunes need something else.
- Are GPUStack or NVIDIA LLM Router a good fit?
- Is [Omnigent](https://omnigent.ai/) worth adding as a harness? It runs OpenCode, Codex, Claude Code and others behind one API, with sandboxes and scheduled runs. It’s still alpha and overlaps with the runner. Proposed: look again once it’s stable.

## Rejected

- **GitHub Agentic Workflows:** GitHub only, and can’t group work by model.
- **OpenHands for version one:** it [already turns labeled issues into draft PRs](https://docs.openhands.dev/openhands/usage/agent-canvas/prebuilt/issue-to-pr), but GitHub is only the first milestone. Later jobs need the shared queue, containers, model grouping and event log, and using it would put off building them.
- **Kubernetes for models:** hands out whole GPUs, so it can’t decide which models share memory.
- **Airflow, Dagster:** a server and database for one loop.
- **Ollama:** swaps models itself, and only llama-swap should.
- **Cloud fallback in llama-swap:** all model work stays on the Spark.
- **GridCore, gpuqueue, vramsched:** too young to depend on.
