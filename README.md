<div align="center">
  <h1>CodeClimb benchmark</h1>
  <h3>Coding-agent benchmark: measure whether skills, MCP servers and a software factory improve a coding agent</h3>
  <p><a href="#quickstart">Quickstart</a> · <a href="#guides">Guides</a> · <a href="#see-it-in-action">See it in action</a> · <a href="#learn-more">Learn more</a> · <a href="#questions-and-troubleshooting">Questions</a></p>
  <h3>Sponsored by&nbsp;
    <a href="https://inngest.link/dai-gh"><picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/sponsors/inngest-dark.svg">
      <img src="assets/sponsors/inngest-light.svg" alt="Inngest" height="16">
    </picture></a>
  </h3>
</div>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/itsdecodingai/codeclimb" alt="License"></a>
  <img src="https://img.shields.io/badge/stacks-Inngest_vs._LangChain-black" alt="stacks: Inngest vs. LangChain">
  <a href="https://harborframework.com/docs"><img src="https://img.shields.io/badge/harbor-0.25.0-blue" alt="harbor: 0.25.0"></a>
</p>

All of us are obsessed with setting up the right skills, MCP servers and documentation links in `AGENTS.md`. This benchmark measures whether that complexity helps: bare Claude Code passed 95% of the tests it never saw, and a software factory passed about 90% at 2.2 to 2.4 times `bare`'s cost.

This branch is a [Harbor](https://harborframework.com/docs) benchmark. A harness (Claude Code on Opus 5.5 at medium effort) gets the build spec of [CodeClimb](https://github.com/itsdecodingai/codeclimb/tree/main), a long-running agent, and builds it with zero human input on two stacks: [Inngest](https://inngest.link/dai-gh) and LangChain. It runs 4 arms of starting context per stack, a build-ticket-by-build-ticket workflow on [Matt Pocock's skills](https://github.com/mattpocock/skills), and 10 maintenance tasks per stack on the reference builds: 90 trials.

The harness never grades itself. A verifier reruns every check on a clean copy of the build, in a separate container the harness can't reach. No trial starts until both reference builds reach reward 1.0 under that verifier, and GitHub is blocked so the harness can't read the answer.

## How it works

![Harbor takes trials from a queue and runs them side by side: Claude Code in a trial container, a Docker sandbox sidecar beside it, and a separate verifier container that grades the code](assets/architecture.png)

- **Build spec** — `specs/<stack>/spec.md` states what to build and `e2e.md` the done signal: seven mock nights. They reach the harness as `SPEC.md` and `E2E.md`; both stacks get the same scenarios, configs and checks.
- **Arm** — the extra context a trial starts with: `bare`, `skills`, `mcp-docs` or `full`, set in `job-configs/<stack>-<arm>.yaml`. The task never changes.
- **Trial** — `job-configs/run-all.sh` queues 30 jobs of 3 trials each and Harbor runs 3 at a time. Each trial is a pair of containers: the harness in one, its own Docker daemon (a `docker:27-dind` sidecar) for the build's sandboxes in the other, with the open web, GitHub excepted.
- **Verifier** — a second pair of containers gets the build and runs `verifier/run.py`: 34 checks on a clean copy, reward = checks passed / 34. 40 hidden tests and 17 to 18 real-model tests are reported beside it.
- **Analysis** — `analyze.py` turns the job folders into `trials.jsonl` and the report: reward per cell, arm effects, the stack comparison, cost and code metrics.

Each trial builds this loop from its build spec:

![CodeClimb architecture: experiment, evaluate on dev, repeat until done, then evaluate on test](assets/architecture-codeclimb.png)

## 📬 Learn to Build Long-Running Agents

> Join 45k+ engineers reading [the Decoding AI Magazine](https://www.decodingai.com/) and watching [the Decoding AI YouTube channel](https://www.youtube.com/@itsdecodingai) to learn to build durable, secure long-running agents.

<a href="https://www.decodingai.com/" target="_blank">
  <img src="assets/decodingai-banner.jpg" alt="Decoding AI Magazine" width="100%"/>
</a>

## Quickstart

**Needs:** Docker running · uv · Python 3 · no keys for the free checks · $0 ([cost by path](guides/01_setup.md#cost)) · 6 CPUs and 6 GB of memory for a trial, no GPU

```bash
git clone -b benchmark https://github.com/itsdecodingai/codeclimb.git codeclimb-benchmark && cd codeclimb-benchmark
uv tool install harbor==0.25.0
git fetch origin main langchain 'refs/heads/benchmark-maint-*:refs/heads/benchmark-maint-*'
DRY=1 job-configs/run-all.sh 3                                     # assemble every task, check all 30 jobs
CODECLIMB_VERIFIER_FAMILIES=basic harbor run -c job-configs/inngest-nop.yaml -y # the floor: no harness
```

In about 30 seconds the dry run prints `ok <job>, 3 attempts` for each of the 30 jobs. The last command grades the given inputs with no harness: reward 0.029 (1 of 34 checks, `install`) in about 2 minutes once the task image is built (measured 2026-11-13), written to `jobs/inngest-nop/<trial>/verifier/reward.json`.

### Set up with your coding agent

```txt
Clone the benchmark branch of https://github.com/itsdecodingai/codeclimb, follow guides/ from
01_setup.md onward (00_troubleshooting.md on any error), and set it up until
DRY=1 job-configs/run-all.sh 3 prints ok for all 30 jobs and the unit tests of
guides/02_running.md#unit-tests pass. Run only the $0 commands. Ask me for
CLAUDE_CODE_OAUTH_TOKEN, LANGSMITH_API_KEY and any other key before a step that needs one.
```

## Guides

| Guide | Read it when |
|---|---|
| [01_setup.md](guides/01_setup.md) | You install Harbor, fetch the reference builds, fill `.env`, or want the cost of each run path |
| [02_running.md](guides/02_running.md) | You run the free checks, grade a reference build, run a probe, one job, a maintenance task or the full run, continue a stopped run, regrade, or produce the report |
| [03_how_it_works.md](guides/03_how_it_works.md) | You need what a trial does, how tasks, jobs and parallel trials map to containers, the arms and workflows, the verifier's check families, the article's words in this repo's vocabulary, the files a run writes, the code layout, or Security: what runs where and what leaves the machine |
| [00_troubleshooting.md](guides/00_troubleshooting.md) | A script refuses to start, a reference grade fails, a run stops on a usage limit, or a reward looks wrong |

The contract behind all of it is [docs/codeclimb-eval-spec.md](docs/codeclimb-eval-spec.md); the vocabulary is [GLOSSARY.md](GLOSSARY.md); decisions that are hard to reverse are in [docs/adr/](docs/adr/).

## Who is this for

| Audience | What you get |
|---|---|
| Engineers choosing the context for a coding agent (skills, MCP servers, docs) | A 2 × 2 of arms per stack with reward, cost and time per trial, so you can see whether a lever pays for itself |
| Engineers building their own agent benchmark | A working Harbor setup: a verifier out of the harness's reach, reference gates, a leak scan, usage-limit stops and a regrade rule |

## See it in action

**The full run of 2026-11-20 to 2026-11-24**, with its last regrades on 2026-11-25. 90 trials of Claude Code 2.1.322 on Opus 5.5 at medium effort: 5 build cells and 10 maintenance tasks per stack, 3 trials each, 3 at a time on an Apple M2 Max, started with one command.

```bash
./start-full-run.sh
```

The run answers 4 comparisons, each on both stacks:

![The 4 comparisons of the benchmark, Inngest vs. LangChain: vendor setup, software factory, code quality, adding features and solving bugs](assets/example-benchmark-comparisons.png)

**Arms.** Nearly every build reaches reward 1.0, so the cells differ on the rest: `bare` passes 95% of the hidden and real tests on both stacks, the best other arm adds 1.1 points and the worst loses 12.7, and [Inngest](https://inngest.link/dai-gh) builds finish 1.6 to 1.8 times faster except on `mcp-docs`:

| Arm | [Inngest](https://inngest.link/dai-gh) $ / trial | Inngest agent min | Inngest hidden and real passed | LangChain $ / trial | LangChain agent min | LangChain hidden and real passed |
|---|---|---|---|---|---|---|
| `bare` | 12.65 | 46.9 | 95.3% | 13.53 | 83.0 | 94.8% |
| `skills` | 11.57 | 45.8 | 91.3% | 13.77 | 73.0 | 95.9% |
| `mcp-docs` | 13.49 | 71.1 | 88.9% | 13.86 | 75.0 | 90.4% |
| `full` | 11.81 | 48.0 | 95.3% | 15.01 | 78.1 | 82.1% |

**Workflows.** Against the mean of the 4 one-shot arms, the pocock workflow (a software factory on Matt Pocock's skills) costs 2.1 to 2.5 times as much, passes no more hidden and real tests, and ends with 34.0 of 39 ([Inngest](https://inngest.link/dai-gh)) and 31.3 of 42 (LangChain) build tickets done:

| Stack | Workflow | Trials at reward 1.0 | Hidden and real tests passed | Mean $ per trial | Agent time, min |
|---|---|---|---|---|---|
| [Inngest](https://inngest.link/dai-gh) | one-shot | 12 / 12 | 93% | 12.38 | 53 |
| [Inngest](https://inngest.link/dai-gh) | pocock | 3 / 3 | 91% | 30.92 | 113 |
| LangChain | one-shot | 11 / 12 | 91% | 14.04 | 77 |
| LangChain | pocock | 3 / 3 | 90% | 29.23 | 110 |

4 pocock trials were first graded while the real tier's GitHub Copilot login was failing, which put the cells at 87% ([Inngest](https://inngest.link/dai-gh)) and 74% (LangChain); the table counts their regrades on the Claude API.

**Code quality.** Against the `full` one-shot builds, pocock writes twice the files, about 40% fewer type escapes, under half the lint findings, and takes line coverage from about 30% to about 70%:

| Metric | [Inngest](https://inngest.link/dai-gh) `full` one-shot | Inngest pocock | LangChain `full` one-shot | LangChain pocock |
|---|---|---|---|---|
| Files | 33 | 67 | 31 | 62 |
| Code lines | 4,466 | 6,016 | 4,886 | 5,022 |
| Test lines | 195 | 1,468 | 315 | 933 |
| Type escapes per 1,000 lines | 33.3 | 20.2 | 36.8 | 20.0 |
| Lint findings per 1,000 lines | 172 | 73 | 185 | 67 |
| Max function complexity | 82 | 54 | 69 | 53 |
| Line coverage % | 27.1 | 71.7 | 32.9 | 66.9 |

**Maintenance.** On 4 changes and 6 repairs per stack, each from a reference build on the `bare` arm, LangChain resolves every trial and the gap in cost and agent time closes:

| | [Inngest](https://inngest.link/dai-gh) | LangChain |
|---|---|---|
| Trials resolved | 27 / 30 | 30 / 30 |
| Changes | 10 / 12 | 12 / 12 |
| Repairs | 17 / 18 | 18 / 18 |
| Hidden tests passed | 95.3% | 95.5% |
| $ / trial | 0.82 | 0.88 |
| Agent time, min | 7.4 | 8.8 |

No arm effect on reward or cost is detectable at 3 trials per cell. Every table, the code metrics and the trials kept out: [docs/results/metrics.md](docs/results/metrics.md).

The run above took 5 days, stopped and continued three times, and its real tier started on a GitHub Copilot login; every pocock trial graded on that login was regraded on the Claude API, and `start-full-run.sh` now puts the real tier there. Every departure from one clean run is in [docs/results/reproduce.md](docs/results/reproduce.md).

### Run it with your coding agent

```txt
In the benchmark branch of https://github.com/itsdecodingai/codeclimb (set up per
guides/01_setup.md if it isn't yet), follow guides/02_running.md#full-run and
#continue-a-stopped-run to run the benchmark with ./start-full-run.sh, until it prints
"all done; analyze with", then run that analyze.py command per #analysis. Use
00_troubleshooting.md on any error. Before starting, ask me for the keys of
01_setup.md#environment-variables and my go-ahead for about $560 of subscription usage.
```

## Learn more

| # | Article | Video |
|---|---|---|
| 1 | [How to Build a Durable and Secure Long-Running Agent](https://www.decodingai.com/p/build-durable-secure-long-running-agents) | — |
| 2 | [Inngest vs LangChain: Which Durable Agent Stack to Pick?](https://www.decodingai.com/p/inngest-vs-langchain-durable-agent-stack) | — |
| 3 | [I Benchmarked My Claude Code Setup. I Was Shocked.](https://www.decodingai.com/p/inngest-vs-langchain-coding-agents-benchmark) | — |

## Sponsors

<p align="center"><i>Thanks again to <a href="https://inngest.link/dai-gh"><b>Inngest</b></a> for sponsoring this project and keeping it free!</i></p>

<p align="center">
  <a href="https://inngest.link/dai-gh"><img src="assets/sponsors/inngest-banner.png" alt="Inngest x Decoding AI" width="80%"></a>
</p>

<p align="center"><a href="https://inngest.link/dai-gh">Try Inngest for free here</a> (free plan with 50k executions/month, or self-host it, since it's open-source)</p>

<h3 align="center">Build AI agents and workflows that survive crashes, retries, and long waits:</h3>

<p align="center">
  <a href="https://inngest.link/dai-gh"><img src="https://img.shields.io/badge/Start_building_for_free-c0392b?style=for-the-badge" alt="Start building for free" height="40"></a>
</p>

## Questions and troubleshooting

Open a [GitHub issue](https://github.com/itsdecodingai/codeclimb/issues) for questions and bugs. Known failures and their fixes are in [00_troubleshooting.md](guides/00_troubleshooting.md).

## 📬 Learn to Build Long-Running Agents

> Join 45k+ engineers reading [the Decoding AI Magazine](https://www.decodingai.com/) and watching [the Decoding AI YouTube channel](https://www.youtube.com/@itsdecodingai) to learn to build durable, secure long-running agents.

<a href="https://www.decodingai.com/" target="_blank">
  <img src="assets/decodingai-banner.jpg" alt="Decoding AI Magazine" width="100%"/>
</a>

## Star history

<a href="https://www.star-history.com/?type=date&repos=itsdecodingai%2Fcodeclimb">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=itsdecodingai/codeclimb&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=itsdecodingai/codeclimb&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=itsdecodingai/codeclimb&type=date&legend=top-left" />
 </picture>
</a>

## License

[Apache License 2.0](LICENSE)
