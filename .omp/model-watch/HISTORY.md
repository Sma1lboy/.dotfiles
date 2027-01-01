# model-watch history

## 2026-10-01
**Part 1**: `smol` openai-codex/gpt-6-sol → gpt-6.1-sol (id found in pi-catalog 18.4.9 `openai-codex.kdl`). All other roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6-luna). No newer anthropic ids in catalog; announcements not cross-checked beyond catalog.

**Part 2** (report only; aggregator figures, unverified against primary sources):
- SWE-bench Pro (benchlm.ai/benchmarks/swe-bench-pro): Claude Opus 5.5 89.9%, Sonnet 5.5 81.3%, Fable 5.1 81.2%. morphllm lists a different standardized set (Muse Spark 1.1 61.5% public) — different version, not comparable.
- Terminal-Bench 4.0 (codingfleet.com / morphllm.com): Opus 5.5 66.4%, GPT-6 Astra 57.9%, Fable 5.1 55.8%, Opus 5 52.3%.
- Terminal-Bench 2.1: GLM 5.3 listed as new entrant (https://codingfleet.com/blog/terminal-bench-leaderboard-2026/), score not verified.
- benchlm.ai overall: GPT-6 Astra 88.69, Opus 5.5 87.68, Sonnet 5.5 83.28.
- No candidate clearly stronger than current modelRoles.


## 2026-10-02
**Part 1**: no change. pi-catalog 18.4.12: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl (mythos-5-1 and gpt-5.6-* are other/older families).

**Part 2** (report only; aggregator figures, unverified against primary sources):
- SWE-bench Pro (https://benchlm.ai/benchmarks/swe-bench-pro): unchanged — Opus 5.5 89.9%, Sonnet 5.5 81.3%, Fable 5.1 81.2%.
- Terminal-Bench 2.1 (https://benchlm.ai/benchmarks/terminalbench21, as of 2026-09-30): SWE-2 92.8%, GPT-5.6 Sol 91.9%, DeepSeek V4.1 Flash 90.6%; near saturation. SWE-2 / DeepSeek V4.1 Flash are new names; not in omp catalog.
- Terminal-Bench 4.0 (https://benchlm.ai/benchmarks/terminal-bench-4): GPT-6 Astra leads at 58.18% in this snapshot (previous entry cited Opus 5.5 66.4% from other sources — sources disagree, not comparable).
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-03
**Part 1**: no change. pi-catalog 18.5.1: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl.

**Part 2** (report only; aggregator figures, unverified against primary sources):
- SWE-bench Pro (https://benchlm.ai/benchmarks/swe-bench-pro, Oct 2026): unchanged — Opus 5.5 89.9%, Sonnet 5.5 81.3%, Fable 5.1 81.2%.
- Terminal-Bench 2.1 (https://benchlm.ai/benchmarks/terminalbench21, as of 2026-09-30): unchanged — SWE-2 92.8%, GPT-5.6 Sol 91.9%, DeepSeek V4.1 Flash 90.6%. SWE-2 not in omp catalog.
- Terminal-Bench 4.0 (https://benchlm.ai/benchmarks/terminal-bench-4): no new data seen.
- DeepSWE v1.1 leaderboard exists (https://codingfleet.com/blog/deepswe-v11-leaderboard-2026/); scores not retrieved.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-04
**Part 1**: no change. pi-catalog 18.6.1: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl.

**Part 2** (report only; aggregator figures, unverified against primary sources):
- SWE-bench Pro (https://benchlm.ai/benchmarks/swe-bench-pro): unchanged — Opus 5.5 89.9%, Sonnet 5.5 81.3%, Fable 5.1 81.2%, Mythos 5 80.3%; Sakana Fugu-Ultra 73.7% (not in omp). benchlm notes ~30% of public tasks reportedly broken.
- Terminal-Bench 4.0 (https://benchlm.ai/benchmarks/terminal-bench-4, snapshot 2026-10-02): GPT-6 Astra 58.18% (max) narrowly ahead of Fable 5.1 57.88%; effectively tied.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-07
**Part 1**: no change. pi-catalog 18.8.0: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl.

**Part 2** (report only; aggregator figures, unverified against primary sources):
- SWE-bench Pro (https://benchlm.ai/benchmarks/swe-bench-pro): unchanged — Opus 5.5 89.9%, Sonnet 5.5 81.3%, Fable 5.1 81.2%, Mythos 5 80.3%; Sakana Fugu-Ultra 73.7% (not in omp).
- Terminal-Bench 4.0 (https://benchlm.ai/benchmarks/terminal-bench-4, snapshot 2026-10-06): Opus 5.5 64.85%, Sonnet 5.5 61.82% now lead; GPT-6 Astra / GPT-6.1 Sol 58.18%; Fable 5.1 57.88%. Changed vs 10-04 snapshot (where Astra led) — new Opus/Sonnet entries.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-08
**Part 1**: no change. pi-catalog 18.8.5: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl.

**Part 2** (report only; aggregator figures, unverified against primary sources):
- SWE-bench Pro (https://benchlm.ai/benchmarks/swe-bench-pro, snapshot 2026-10-08): unchanged — Opus 5.5 89.9%, Sonnet 5.5 81.3%, Fable 5.1 81.2%, Mythos 5 80.3%, Sakana Fugu-Ultra 73.7% (not in omp), Qwen3.8 Max 67.7%, Tencent Hy4 preview 65.7%.
- Terminal-Bench 4.0 (https://benchlm.ai/benchmarks/terminal-bench-4, snapshot 2026-10-07): unchanged vs 10-07 — Opus 5.5 64.85%, Sonnet 5.5 61.82%, GPT-6 Astra / GPT-6.1 Sol 58.18%, Fable 5.1 57.88%.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-10
**Part 1**: no change. pi-catalog 18.8.8: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl.

**Part 2** (report only; aggregator figures, unverified against primary sources):
- Search found no new October data. Latest DeepSWE v1.1 snapshot (https://codingfleet.com/blog/deepswe-v11-leaderboard-2026/, updated 2026-07-25): Opus 5 74.0%, GPT-5.6 Sol 72.7%, Fable 5 69.7%, Kimi K3 68.5%; older than the benchlm figures below.
- SWE-bench Pro / Terminal-Bench 4.0 (benchlm, last recorded 2026-10-08): unchanged — Opus 5.5 89.9% / 64.85%, Sonnet 5.5 81.3% / 61.82%.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-11
**Part 1**: no change. pi-catalog 18.9.1: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl (haiku-5-5 and mythos-5-1 exist but no role uses those families).

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No October model releases or re-scores found. Terminal-Bench 4.0 mirrors disagree by evaluator: Vals snapshot 2026-09-27 (https://benchlm.ai/benchmarks/vals-terminal-bench-4) Opus 5.5 61.62%, GPT-6 Astra 57.07%, Sonnet 5.5 53.03%; LLM Stats (https://llm-stats.com/benchmarks/terminal-bench-4.0) GPT-6 Astra 57.7%, Fable 5.1 55.8%. Not comparable across evaluators.
- SWE-bench Pro: no new data (last recorded 2026-10-08: Opus 5.5 89.9%).
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-12
**Part 1**: no change. pi-catalog 18.10.2: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl (haiku-5-5 and mythos-5-1 exist but no role uses those families).

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new releases or re-scores found. Latest recorded benchlm figures unchanged: SWE-bench Pro Opus 5.5 89.9% / Sonnet 5.5 81.3% (https://benchlm.ai/benchmarks/swe-bench-pro); Terminal-Bench 4.0 Opus 5.5 64.85% / Sonnet 5.5 61.82% (https://benchlm.ai/benchmarks/terminal-bench-4). Third-party blogs disagree on leaders (vendor-run vs Scale standardized), so no cross-source comparison.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-14
**Part 1**: no change. pi-catalog 18.10.4: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl (haiku-5-5 and mythos-5-1 exist but no role uses those families).

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new releases or re-scores found. Terminal-Bench 4.0 mirrors still disagree by evaluator/harness (Vals 2026-09-27 https://benchlm.ai/benchmarks/vals-terminal-bench-4: Opus 5.5 61.62%, GPT-6 Astra 57.07%; LLM Stats https://llm-stats.com/benchmarks/terminal-bench-4.0: GPT-6 Astra 57.7%, Fable 5.1 55.8%); not comparable across sources.
- SWE-bench Pro: no new data (last recorded 2026-10-08: Opus 5.5 89.9%).
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-15
**Part 1**: no change. pi-catalog 18.11.1: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl.

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new releases found. Blog figures unchanged: Terminal-Bench 4.0 (tbench.ai board, checked 2026-10-06) Opus 5.5 64.8%, Sonnet 5.5 61.8%, two GPT-6 variants 58.2% (https://codingfleet.com/blog/tag/Claude%20Sonnet%205.5/); SWE-bench Pro (provider-reported) Opus 5.5 89.9%, Sonnet 5.5 81.3% (https://codingfleet.com/blog/swe-bench-pro-leaderboard-2026/). Sources conflict on versions/leaders; not compared across.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-16
**Part 1**: no change. pi-catalog 18.11.2: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl.

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new releases or re-scores found. Unchanged: Terminal-Bench 4.0 (tbench.ai board via https://codingfleet.com/blog/tag/Claude%20Sonnet%205.5/, checked 2026-10-06) Opus 5.5 64.8%, Sonnet 5.5 61.8%; SWE-bench Pro (provider-reported, https://codingfleet.com/blog/swe-bench-pro-leaderboard-2026/) Opus 5.5 89.9%, Sonnet 5.5 81.3%. Terminal-Bench 2.1 is a different version (DeepSeek V4.1 Flash 90.6% there); not compared.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-17
**Part 1**: no change. pi-catalog 18.11.3: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl.

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new releases or re-scores found. Unchanged: Terminal-Bench 4.0 (tbench.ai board via https://codingfleet.com/blog/tag/Claude%20Sonnet%205.5/, checked 2026-10-06) Opus 5.5 64.8%, Sonnet 5.5 61.8%, GPT-6 Astra / GPT-6.1 Sol 58.2%; SWE-bench Pro (provider-reported, https://codingfleet.com/blog/swe-bench-pro-leaderboard-2026/) Opus 5.5 89.9%, Sonnet 5.5 81.3%. Sources still conflict on leaders (vendor-run vs standardized); not compared across.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-18
**Part 1**: no change. pi-catalog 18.12.1: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl.

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new releases or re-scores found. Unchanged: Terminal-Bench 4.0 (tbench.ai board via https://codingfleet.com/blog/tag/Claude%20Sonnet%205.5/, checked 2026-10-06) Opus 5.5 64.8%, Sonnet 5.5 61.8%; SWE-bench Pro (provider-reported, https://codingfleet.com/blog/swe-bench-pro-leaderboard-2026/) Opus 5.5 89.9%. Other search results cite older/different versions; not compared.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-19
**Part 1**: no change. pi-catalog 18.12.2: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl.

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new releases or re-scores found. Unchanged: Terminal-Bench 4.0 (tbench.ai board via https://codingfleet.com/blog/tag/Claude%20Sonnet%205.5/, checked 2026-10-06) Opus 5.5 64.8%, Sonnet 5.5 61.8%, GPT-6 Astra / GPT-6.1 Sol 58.2%; SWE-bench Pro (provider-reported, https://codingfleet.com/blog/swe-bench-pro-leaderboard-2026/) Opus 5.5 89.9%, Sonnet 5.5 81.3%. Other snapshots (Artificial Analysis Sep 10, BenchLM Aug 29) are older and differ; not compared.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-20
**Part 1**: no change. pi-catalog 18.12.3: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl.

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new releases or re-scores found. Unchanged: Terminal-Bench 4.0 (tbench.ai board via https://codingfleet.com/blog/tag/Claude%20Sonnet%205.5/, checked 2026-10-06) Opus 5.5 64.8%, GPT-6 Astra / GPT-6.1 Sol 58.2%; SWE-bench Pro (provider-reported, https://codingfleet.com/blog/swe-bench-pro-leaderboard-2026/) Opus 5.5 89.9%, Sonnet 5.5 81.3%. Terminal-Bench 2.1 is a different version; not compared.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-21
**Part 1**: no change. pi-catalog 18.12.5: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl (claude-haiku-5-5 and claude-mythos-5-1 exist but are not in modelRoles families).

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new releases or re-scores found. Unchanged: Terminal-Bench 4.0 (tbench.ai board via https://codingfleet.com/blog/tag/Claude%20Sonnet%205.5/) Opus 5.5 64.8%, Sonnet 5.5 61.8%, GPT-6 Astra / GPT-6.1 Sol 58.2%; SWE-bench Pro (provider-reported, https://codingfleet.com/blog/swe-bench-pro-leaderboard-2026/) Opus 5.5 89.9%, Sonnet 5.5 81.3%. Older roundups use different versions/model names; not compared.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-22
**Part 1**: no change. pi-catalog 18.12.6: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl.

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new releases or re-scores found since 2026-10-21. Latest search surfaced only older/other-version items (e.g. Cognition SWE-2 on Terminal-Bench 2.1, https://www.datalearner.com/en/ai-models/pretrained-models/swe-2; BenchLM Terminal-Bench 2 page https://www.benchlm.ai/benchmarks/terminal-bench-2); different versions from the 4.0 figures tracked above, not compared. SWE-2 is not in omp.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-23
**Part 1**: no change. pi-catalog 18.12.6: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl.

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new releases or re-scores found. Search surfaced only September snapshots (SWE-bench Pro leaderboard, https://www.morphllm.com/swe-benchmark; Cognition SWE-2 on Terminal-Bench 2.1, https://www.datalearner.com/en/ai-models/pretrained-models/swe-2; https://tbench.ai/news). Different versions from the Terminal-Bench 4.0 figures tracked above; not compared.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-24
**Part 1**: no change. pi-catalog 18.12.6: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl.

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new releases or re-scores found. Search surfaced only Aug/Sep snapshots (SWE-bench Pro leaderboard, https://www.morphllm.com/swe-benchmark; Cognition SWE-2 on Terminal-Bench 2.1, https://www.datalearner.com/en/ai-models/pretrained-models/swe-2; https://benchlm.ai/benchmarks/terminalBench notes Terminal-Bench 4.0 is current). Different versions from the 4.0 figures tracked above; not compared.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-25
**Part 1**: no change. pi-catalog 18.12.6: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl.

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new releases or re-scores found. Unchanged: SWE-bench Pro (provider-reported, https://www.morphllm.com/swe-benchmark) Opus 5.5 89.9%, Sonnet 5.5 81.3%; Terminal-Bench 4.0 (https://codingfleet.com/blog/tag/Claude%20Sonnet%205.5/) Opus 5.5 64.8%, Sonnet 5.5 61.8%. Terminal-Bench 4.0 is scored per model+harness (https://www.tbench.ai/news/terminal-bench-4-0); one index lists Mythos 5.1 at 60.9% (unverified, https://benchlm.ai/benchmarks/terminalBench4). Terminal-Bench 2.1 items (Cognition SWE-2 92.8%, https://www.datalearner.com/en/ai-models/pretrained-models/swe-2) are a different version; not compared.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-26
**Part 1**: no change. pi-catalog 18.12.6: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl.

**Part 2** (report only; aggregator figures, unverified against primary sources):
- DeepSeek V4.1 Flash 1017 (minor Oct update): Terminal-Bench 4.0 31.2 → 42.3, measured via Claude Code harness, not DeepSeek's own (https://benchmarklist.com/models/deepseek-deepseek-v4.1-flash-1017/). Well below Opus 5.5 64.8% (4.0, tracked above); not in omp.
- Terminal-Bench 4.0 is scored per model+harness (https://www.datalearner.com/en/benchmarks/terminal-bench-4-0). No SWE-bench Pro changes found.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-27
**Part 1**: no change. pi-catalog 18.13.1: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). Catalog also lists haiku-5-5, mythos-5-1, gpt-6.1-terra (other families/not in roles); no newer ids in same families.

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new vendor releases or re-scores found. Surfaced only older/other-version items (Cognition SWE-2, https://www.datalearner.com/en/ai-models/pretrained-models/swe-2; SWE-bench Pro, https://www.morphllm.com/swe-benchmark; Recursive Flint 40B reportedly 89.7% SWE-bench Pro v2 / 54.9% Terminal-Bench 2.1, unverified, version differs from tracked 4.0 figures; not compared).
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-28
**Part 1**: no change. pi-catalog 18.13.3: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl (gpt-6.1-terra, haiku-5-5, mythos-5-1 exist but are other families).

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new vendor releases or re-scores found. Terminal-Bench 4.0 official leaderboard snapshot (Oct 1): GPT-6 Astra/Codex 58.18%, Fable 5.1/Claude Code 57.88%, statistically tied (https://presenc.ai/research/terminal-bench-leaderboard-2026; https://www.datalearner.com/en/benchmarks/terminal-bench-4-0). No SWE-bench Pro changes found.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-29
**Part 1**: no change. pi-catalog 18.13.3: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in models.json / kdl (gpt-6.1-terra, haiku-5-5, mythos-5-1 exist but are other families).

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new vendor releases or re-scores found. Terminal-Bench 4.0 (scored per model+harness) snapshots disagree: Vals run Opus 5.5 61.62% / GPT-6 Astra 57.07% / Sonnet 5.5 53.03% (https://benchlm.ai/benchmarks/vals-terminal-bench-4); AA version GPT-6 Astra 59.1% (https://artificialanalysis.ai/evaluations/terminalbench-v4-0). No SWE-bench Pro changes found. Unverified mention of Gemini 4 Argon limited rollout (https://tech-insider.org/terminal-bench-4-opus-5-5-gemini-argon-leaderboard-2026/); not in omp.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-30
**Part 1**: no change. pi-catalog 18.14.0: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in catalog (gpt-6.1-terra, haiku-5-5, mythos-5-1 exist but are other families).

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new vendor releases or re-scores found. Search returned only stale Terminal-Bench 4.0 snapshots (Aug/Sep): Opus 5 51.82% (https://benchlm.ai/benchmarks/terminalBench4), Mythos 5.1 60.9% (Sep 2, https://anotherwrapper.com/tools/llm-pricing/evals/terminal-bench-4-0); Snorkel leaderboard https://snorkel.ai/leaderboard/terminal-bench-4-0/. Sources disagree; no SWE-bench Pro scores found.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-10-31
**Part 1**: no change. pi-catalog 18.14.1: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in catalog (gpt-6.1-terra, haiku-5-5, mythos-5-1 exist but are other families).

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new vendor releases or re-scores found. Terminal-Bench 4.0 (Oct 1 official snapshot): GPT-6 Astra/Codex 58.18% vs Fable 5.1/Claude Code 57.88%, statistically tied (https://presenc.ai/research/terminal-bench-leaderboard-2026). Sep 2 snapshot Mythos 5.1 60.9% (https://anotherwrapper.com/tools/llm-pricing/evals/terminal-bench-4-0); sources disagree. Cognition SWE-2: 92.8 on TB 2.1 but 27.3 on TB 4.0 (https://www.datalearner.com/en/ai-models/pretrained-models/swe-2); versions not comparable. No Oct SWE-bench Pro results found.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-11-01
**Part 1**: no change. pi-catalog 18.15.0: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in catalog (gpt-6.1-terra, haiku-5-5, mythos-5-1 exist but are other families).

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new vendor releases or re-scores found. Terminal-Bench 4.0: tbench.ai board via Developers Digest (Oct 17) shows Opus 5.5 64.8% ±3.1 (https://www.developersdigest.tech/benchmarks/terminal-bench); Anthropic self-reports 66.4% (not on public board, https://presenc.ai/research/terminal-bench-leaderboard-2026). Older snapshots disagree (https://benchlm.ai/benchmarks/terminalBench4). No new SWE-bench Pro results.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-11-02
**Part 1**: no change. pi-catalog 18.15.0: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in catalog (gpt-6.1-terra, haiku-5-5, mythos-5-1 exist but are other families).

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new vendor releases or re-scores found; latest items are Sep 2026. SWE-bench Pro snapshot (Sep 8): Fable 5.1 81.2%, Fable 5/Mythos 5 80.3%, Opus 5 79.2% (https://codingfleet.com/blog/tag/coding%20benchmark/?page=3). Terminal-Bench 4.0 is current version, not comparable with 2.x/3.0 scores (https://benchlm.ai/benchmarks/terminalBench4).
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-11-03
**Part 1**: no change. pi-catalog 18.16.0: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in catalog (gpt-6.1-terra, haiku-5-5, mythos-5-1 exist but are other families).

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new vendor releases or re-scores found; newest items are Sep 2026. Terminal-Bench 4.0 snapshots still disagree by harness: Vals Opus 5.5 61.62% (https://benchlm.ai/benchmarks/vals-terminal-bench-4), AA GPT-6 Astra 59.1% (https://benchlm.ai/benchmarks/aaTerminalBench4). No new SWE-bench Pro results (https://www.datalearner.com/en/benchmarks/swe-bench-pro).
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-11-04
**Part 1**: no change. pi-catalog 18.16.0: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in catalog (gpt-6.1-terra, haiku-5-5, mythos-5-1 exist but are other families).

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new vendor releases or re-scores found; newest items are Sep 2026. Terminal-Bench 4.0 sources still disagree: AA GPT-6 Astra xhigh 59.6% / Fable 5.1 55.1% (https://artificialanalysis.ai/pt/evaluations/terminalbench-4-0), Mythos 5.1 60.9% (https://benchmarklist.com/benchmarks/terminal_bench_4/), BenchLM Opus 5 51.82% (https://benchlm.ai/benchmarks/terminalBench4). No SWE-bench Pro scores found.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-11-05
**Part 1**: no change. pi-catalog 18.16.0: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in catalog (gpt-6.1-terra, haiku-5-5, mythos-5-1 exist but are other families).

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new vendor releases or re-scores found; newest items still Sep 2026. Terminal-Bench 4.0 (66 tasks, Aug 2026) sources still disagree by harness: BenchLM Opus 5 51.82% (https://benchlm.ai/benchmarks/terminalBench4), AA GPT-6 Astra 59.1% (https://benchlm.ai/benchmarks/aaTerminalBench4), Fable 5.1 57.9% ±3.8 w/ Claude Code. Cognition SWE-2 weak on TB 4.0 (27.3) vs 92.8 on TB 2.1 – versions not comparable (https://benchmarklist.com/models/cognition-swe-2/). SWE-bench Pro has two versions, not comparable.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-11-06
**Part 1**: no change. pi-catalog 18.17.0: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in catalog (gpt-6.1-terra, haiku-5-5, mythos-5-1 exist but are other families).

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new vendor releases or re-scores found; newest items still Sep/Oct 2026. Terminal-Bench 4.0 (66 tasks, maintenance release) boards still disagree by harness/date: Opus 5.5 64.8% ±3.1 (https://www.developersdigest.tech/benchmarks/terminal-bench), BenchLM Opus 5 51.82% (https://benchlm.ai/benchmarks/terminalBench4). No SWE-bench Pro results from November.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-11-07
**Part 1**: no change. pi-catalog 18.18.0: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in catalog (gpt-6.1-terra, haiku-5-5, mythos-5-1 exist but are other families).

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new vendor releases found. SWE-bench Pro (BenchLM, Nov 6): Opus 5.5 89.9% (vendor-reported), Sonnet 5.5 81.3%, Fable 5.1 81.2% (https://benchlm.ai/benchmarks/swe-bench-pro). Terminal-Bench 4.0: Vals Opus 5.5 65.15% (https://www.vals.ai/benchmarks/terminal-bench-4); AA re-runs Sonnet 5.5 63.6%, Opus 5.5 59.6%, GPT-6 Astra 59.1% (https://codingfleet.com/blog/terminal-bench-4-leaderboard-2026/). Harness-dependent; not comparable across boards.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-11-08
**Part 1**: no change. pi-catalog 18.18.1: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in catalog (gpt-6.1-terra, haiku-5-5, mythos-5-1 exist but are other families).

**Part 2** (report only; aggregator figures, unverified against primary sources):
- No new November vendor releases found. Terminal-Bench 4.0 is a Aug 2026 maintenance release (66 tasks), Vals says methodology unchanged from 2.1 but boards are not comparable across versions (https://vals.ai/benchmarks/terminal-bench-4, https://snorkel.ai/leaderboard/terminal-bench/). Unverified: Qwen3.8-Max SWE-bench Pro 67.7 / TB 2.1 86.6 (https://tech-insider.org/best-ai-model-for-coding-2026/); GPT-6 Astra TB 4.0 57.7% (https://benchmarklist.com/models/openai-gpt-6-astra/).
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-11-09
**Part 1**: no change. pi-catalog 18.18.3: all roles already newest in family (fable-5-1, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No newer ids in catalog (gpt-6.1-terra, haiku-5-5, mythos-5-1 exist but are other families).

**Part 2** (report only; single tracker, self-reported, unverified):
- New: Moonshot Kimi K3.1 Pro (open weights, Nov 5), self-reported Terminal-Bench 4.0 65.7% (https://techpp.com/roundup/ai-model-launch-timeline/). No SWE-bench Pro score found. TB 4.0 (66 tasks) not comparable with 2.1 (https://vals.ai/benchmarks/terminal-bench-4). Not in omp catalog, so no suggestion.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-11-10
**Part 1**: CHANGED. pi-catalog 18.18.6 adds `claude-fable-5-2` (anthropic provider, same family): `slow` and `advisor` anthropic/claude-fable-5-1 → anthropic/claude-fable-5-2. Others already newest in family (opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). Web search found no announcement coverage of Fable 5.2 (only catalog + docs links in pi-catalog), so release is catalog-confirmed only.

**Part 2** (report only; aggregator figures, unverified):
- No new Fable 5.2 benchmark scores found. Latest Fable 5.1 figures: SWE-bench Pro 81.2% (https://benchlm.ai/models/claude-fable-5-1), Terminal-Bench 4.0 55.8% (https://datasciencedojo.com/blog/claude-fable-5-1-performance-and-safety/); harness-dependent, not comparable across versions/boards.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-11-11
**Part 1**: no change. pi-catalog 18.18.8: all roles already newest in family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). New id `claude-mythos-5-2` in catalog (mythos family, not used by any role); gpt-6.1-terra, haiku-5-5 still other families.

**Part 2** (report only; aggregator/self-reported figures, unverified):
- No public benchmark scores yet for Mythos 5.2 or Fable 5.2; BenchLM still lists Mythos 5 at SWE-bench Pro 80.3% / Terminal-Bench 2.0 88% (https://benchlm.ai/models/claude-mythos-5).
- November releases per roundup: SWE-2 Flash, GPT-6 Cyber, Ripple-65B Preview (TB 2.1 80.5% self-reported), Hy4, Kimi K3.1 Pro (TB 4.0 65.7% self-reported vs Opus 5.5 66.4 on same board) (https://thursdai.news/releases/2026-11). TB 4.0 vs 2.1 not comparable. None clearly stronger and in omp catalog.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-11-12
**Part 1**: no change. pi-catalog 18.19.0: all roles already newest in family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No new ids vs 18.18.8 (mythos-5-2, gpt-6.1-terra, haiku-5-5 are other families). Web: GPT-6.1 Astra reported shelved, no public id (https://aiidelist.com/blog/gpt-6-1-astra-update); no GPT-6.1 Luna.

**Part 2** (report only; third-party/vendor figures, unverified):
- Fable 5.2 / Mythos 5.2 officially announced Nov 9 (https://www.anthropic.com/news/claude-fable-and-mythos-5-2). Terminal-Bench-Science 0.1: Fable 5.2 74.6%, Mythos 5.2 75.3% (vendor). Terminal-Bench 4.0: Fable 5.2 ~60%, tied with Opus 5.5; Sonnet 5.5 ~4 pts higher (https://singularitymoments.com/content/fable-52-delivers-huge-math-gains-but-stumbles-on-daily-dev-work/). FrontierCode 2.0: Fable 5.2 49.1% vs Fable 5.1 32.4% (https://af.net/realtime/anthropic-unveils-claude-fable-and-mythos-5-2-with-49-1-coding-score/). No SWE-bench Pro score for 5.2 yet.
- No other new November releases beyond those already logged (Kimi K3.1 Pro TB 4.0 65.7% self-reported; https://thursdai.news/releases/2026-11).
- No candidate available in omp that is clearly stronger than current modelRoles. Note: on TB 4.0, Fable 5.2 (slow/advisor) does not beat Opus 5.5 / Sonnet 5.5 — no action, observation only.

## 2026-11-13
**Part 1**: no change. pi-catalog 18.20.0 (models.json format changed: `providers` is now a compact list, ids at `entry[2][i][0]`): all roles already newest in family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No new anthropic/openai-codex ids vs 18.19.0 (mythos-5-2, haiku-5-5, gpt-6.1-terra are other families).

**Part 2** (report only; aggregator/self-reported figures, unverified):
- Terminal-Bench 4.1 released Nov 9 (verifier fixes; 4.0 trials re-graded, ~1% of rewards changed, scores within prior CIs; 23 configs, top 65.8%) (https://snorkel.ai/?p=20114). Reported 4.1 board: Opus 5.5 65.8%, Sonnet 5.5 63.9%, GPT-6.1 Sol 60.9% (https://local-ai-zone.github.io/blog/November_2026_AI_Model_Updates.html). Do not mix with 4.0 numbers.
- New: Google Gemini 4 family (argon/carbon/hydrogen; hydrogen launched Nov 12, now in catalog under google/vertex/openrouter). AA Terminal-Bench 4.0: Gemini 4 Carbon (High) 65.2%, Kimi K3.1 Pro 67.2% (https://artificialanalysis.ai/evaluations/terminalbench-v4-0); Argon TB 4.0 ~57% (https://computingforgeeks.com/gemini-4-argon-released-features-benchmarks/). No Hydrogen scores found.
- New: Alibaba Qwen 4 (API Nov 11, open weights promised by Dec 20), self-reported TB 4.0 64.1% (https://local-ai-zone.github.io/blog/November_2026_AI_Model_Updates.html); not in omp catalog.
- Fable 5.2: BenchLM shows "93" for SWE-bench Pro but appears to be a percentile, not a score (https://benchlm.ai/models/claude-fable-5-2). SWE-bench Pro leader still Opus 5.5 89.9% (https://benchlm.ai/benchmarks/swe-bench-pro).
- Candidates: Kimi K3.1 Pro (AA TB 4.0 67.2%) and Gemini 4 Carbon (65.2%) are near/slightly above Opus 5.5 on one board, but within harness variance and no SWE-bench Pro scores, and `enabledProviders` is claude-only — not clearly stronger. No suggestion.

## 2026-11-14
**Part 1**: no change. pi-catalog 18.20.0 (same as yesterday): all roles already newest in family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No new anthropic/openai-codex ids (mythos-5-2, haiku-5-5, gpt-6.1-terra are other families). No new OpenAI/Anthropic announcements found.

**Part 2** (report only; aggregator/vendor figures, unverified):
- SWE-bench Pro: Fable 5.2 now shown as 93% (fixes yesterday's "percentile?" doubt), citing Anthropic's Nov 9 system card; Opus 5.5 89.9%, Sonnet 5.5 81.3% (https://benchlm.ai/benchmarks/swe-bench-pro, https://llmlearner.com/rankings/swe-bench-pro). Scale's standardized public set is a different setup with a different leader: Muse Spark 1.1 61.5% (https://www.morphllm.com/swe-bench-pro). Don't compare across the two.
- Gemini 4 Hydrogen (GA Nov 12): Terminal-Bench 4.1 57.0% (Google mini-swe-agent harness, 5 attempts; flagged as not board-comparable) (https://www.benchlm.ai/benchmarks/terminal-bench-2). No SWE-bench score.
- Other Nov 13 releases (HeyGen Decision 1, Hark Handoff 2) are not coding models (https://af.net/realtime/ai-model-releases-november-2026/).
- No candidate available in omp that is clearly stronger than current modelRoles. Current Fable 5.2 (slow/advisor) leads vendor-reported SWE-bench Pro.

## 2026-11-15
**Part 1**: no change. pi-catalog 18.20.2: all roles already newest in family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `gpt-daybreak-{blue,red}-latest` are gated cyber-program aliases, skipped per rules — https://openai.com/index/expanding-daybreak-as-the-cyber-defense-window-narrows/).

**Part 2** (report only; aggregator figures, unverified):
- No new coding-model releases found for Nov 14–15 (latest still Gemini 4 Hydrogen Nov 12, HeyGen Decision 1 Nov 13; https://benchlm.ai/models/swe-2).
- Terminal-Bench 4.0 (Vals, as of Nov 11, mini-swe-agent): Fable 5.2 and Opus 5.5 tied at 65.15%, Sonnet 5.5 64.14% (https://www.vals.ai/benchmarks/terminal-bench-4). Corrects the earlier third-party "~60%" Fable 5.2 figure on that board.
- Terminal-Bench 2.1 (BenchLM, vendor-reported): SWE-2 92.8%, GPT-5.6 Sol 91.9% (https://benchlm.ai/benchmarks/terminalbench21). Different version, not comparable with 4.x.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-11-16
**Part 1**: no change. pi-catalog 18.21.0: all roles already newest in family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `gpt-daybreak-*-latest` skipped). No new OpenAI/Anthropic announcements found.

**Part 2** (report only; vendor/third-party figures, unverified):
- New (Nov 15, single low-quality source): Agnes AI "Agnes 2.5 Pro Theta" open weights (~188B, Apache 2.0), model card claims SWE-bench Pro 64.1 (https://newstodayworld.org/breaking-news/2026/11/16/prince-mario-max-schaumburg-lippe-agnes-ai-posts-188b-open-model-on-hugging-face/). Not in omp catalog.
- Gemini 4 Hydrogen: independent Terminal-Bench 4.0 54% vs Google's TB 4.1 57% (different versions/harnesses) (https://the-decoder.com/googles-gemini-4-hydrogen-outscores-the-bigger-argon-just-four-weeks-after-its-launch/).
- DeepSeek V4.1 Flash (1017 update): DeepSWE v1.1 77.0 (mini-SWE-v2), Terminal-Bench 4.0 42.3 (Claude Code harness) (https://www.morphllm.com/deepseek-v4-1-flash). Baidu ERNIE 5.5 Flash Preview (Nov 11): TB 4.0 46.5 (https://www.orcarouter.ai/blog/ernie-5-5-flash-preview-launch-post-benchmarks).
- No candidate available in omp that is clearly stronger than current modelRoles (Vals TB 4.0: Fable 5.2 / Opus 5.5 65.15%, Sonnet 5.5 64.14%, unchanged).

## 2026-11-17
**Part 1**: no change. pi-catalog 18.22.0: all roles already newest in family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6-astra, gpt-6.1-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` skipped). No new OpenAI/Anthropic announcements found.

**Part 2** (report only; vendor/aggregator figures, unverified):
- New (Nov 17): Alibaba Qwen4-Max. Alibaba reports ~62% lower avg task cost on its internal Work360 eval. Coding results are mixed: roughly level on one coding-agent benchmark but behind elsewhere, and an independent aggregate ranks it below the top US models and Kimi K3.1 Pro (https://venturebeat.com/technology/alibabas-qwen4-max-cuts-ai-task-costs-but-benchmarks-show-an-uneven-challenge-to-frontier-rivals). BenchLM shows its TB 2.1 / coding scores as "coming soon" (https://benchlm.ai/md/compare/qwen4-max-vs-swe-2.md). Not in omp catalog.
- LLM Stats coding index (Nov 2026): Fable 5.2 #1 (49.8), ahead of Opus 5.5 and Sonnet 5.5 (https://llm-stats.com/leaderboards/best-ai-for-coding).
- OpenCode usage (7d to Nov 17): DeepSeek V4.1 Flash leads usage (https://opencode.ai/data/). This is a usage ranking, not a benchmark.
- No candidate available in omp that is clearly stronger than current modelRoles.

## 2026-11-18
**Part 1**: bumped 2 roles. pi-catalog 18.22.2 adds `gpt-6.2-astra` and `gpt-6.2-sol` (in openai-codex models.json and .kdl). OpenAI launched them Nov 17 (https://the-decoder.com/openai-launches-gpt-6-2-astra-and-sol-with-lower-api-prices-and-some-benchmark-gains/).
- plan: `gpt-6-astra` → `gpt-6.2-astra`
- smol: `gpt-6.1-sol` → `gpt-6.2-sol`
- Unchanged: fable-5-2, opus-5-5, sonnet-5-5, gpt-6-luna (no newer luna; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` skipped).

**Part 2** (report only; vendor/third-party figures, unverified):
- GPT-6.2 Astra: Terminal-Bench-Science 0.1 is 77.1% per OpenAI, +9 pts over GPT-6 Astra at <1/3 cost per task. GPT-6.2 Sol scores 68.0% on the same benchmark. API price $8/$40 per MTok. Vals Terminal-Bench 4 reportedly ranks Astra #5 and Sol #7, below Opus 5.5 / Fable 5.2 (https://the-decoder.com/openai-launches-gpt-6-2-astra-and-sol-with-lower-api-prices-and-some-benchmark-gains/, https://www.vals.ai/benchmarks/terminal-bench-4). TB-Science 0.1 is not comparable with TB 4.x.
- Reception: VentureBeat reports negative power-user reception ("essentially unusable"). Artificial Analysis ties Sol's coding-agent decline mostly to a 14-pt drop on SWE-Atlas-QnA-AA (https://venturebeat.com/technology/essentially-unusable-openai-launches-gpt-6-2-astra-and-sol-to-negative-reception-from-ai-power-users). Watch smol/plan quality after this bump.
- No official SWE-bench score for GPT-6.2. The only figure (Verified 79.4%) comes from a "leak" blog and is unreliable (https://apivale.com/blog/gpt-6-2-astra-leaks-benchmarks/).
- No other new coding-model releases found for Nov 17–18. No candidate available in omp is clearly stronger than current modelRoles.

## 2026-11-19
**Part 1**: no change. pi-catalog 19.0.0 (new major version; models.json `openai-codex` list no longer includes `gpt-6.2-*`, but `openai-codex.kdl` still lists `gpt-6.2-astra` / `gpt-6.2-sol`, so the union is the same). All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `gpt-daybreak-*-latest` skipped). No new OpenAI/Anthropic announcements found.

**Part 2** (report only; vendor/secondary figures, unverified):
- New (Nov 18): Google Gemini 4 Neon, which sits between Carbon and Hydrogen. Pricing is $3/$15 per MTok. AA Intelligence Index 61 vs Carbon 60. Reported AA coding index is 58.6 or 59 (sources differ). Google claims coding is at Opus 5.5 level (https://9to5google.com/2026/11/18/gemini-4-neon-announcement/, https://oodaloop.com/briefs/technology/google-launches-gemini-4-neon-with-claude-opus-5-5-level-coding-performance-at-25-lower-api-token-prices/). No SWE-bench / TB 4.x score found. Not in pi-catalog 19.0.0.
- New (Nov 17): Microsoft MAI Code 2 / MAI Code 2 Flash. Microsoft uses DeepSWE 1.1 instead of SWE-bench. Average pass rate 63.2% (Flash 61.0%) across DeepSWE 1.1, TB 2.1, SWE Atlas and FrontierCode v1.1. On Terminal-Bench 2.1, MAI Code 2 scores 84.6% vs GPT-6.1 Sol 85.0% and Opus 5.5 78.7% (Microsoft chart). On SWE Atlas it scores 43.1%, 14.4 pts below Opus 5.5 (https://thenewstack.io/microsoft-mai-code-2/, https://www.unite.ai/?p=522546). TB 2.1 is not comparable with 4.x. Not in pi-catalog.
- Vals index (Nov 18) reports a model in the Sol family at #1 on SWE-bench Verified (96.20%) and TB 2.1 (85.77%), per search summary, unverified (https://www.vals.ai/home).
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-11-20
**Part 1**: no change. pi-catalog 19.0.1 changes the models.json format to a compact `providers` list, so ids are now read from there plus the `.kdl` files. All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `gpt-daybreak-*-latest` skipped). No new OpenAI/Anthropic announcements found.

**Part 2** (report only; vendor/secondary figures, unverified):
- Gemini 4 Neon (Nov 18) is now in pi-catalog 19.0.1 (`gemini-4-neon`). Google's table (via https://officechai.com/ai/gemini-4-neon-benchmarks/) shows:
  - Terminal-Bench 4.1 (cheating-adjusted): Neon 65.2% vs Opus 5.5 65.8% vs GPT-6.2 Sol 61.5%.
  - FrontierCode 2.0: Neon 46.2% / Opus 5.5 47.3% / Sol 43.8%.
  - AutomationBench (version not given): Neon 56.3% vs Opus 5.5 42.5% (Anthropic's own figure is 40.0%) vs Sol 41.3%.
  - "SWE-sweep" (a new benchmark, not SWE-bench): Neon 39.0% (provider harness) / 12.8% (mini-SWE).
  - AA Intelligence Index: Neon 61 vs Opus 5.5 (Max) 59 (https://artificialanalysis.ai/models/comparisons/gemini-4-neon-vs-claude-opus-5-5).
  - No SWE-bench Verified/Pro or DeepSWE score.
- Cloudflare Clairic / Clairic-flash (Nov 18) has no benchmark scores (https://af.net/realtime/ai-model-releases-november-2026/). No other coding-model releases found for Nov 19–20.
- Candidate: Gemini 4 Neon is clearly stronger only on AutomationBench, roughly level with Opus 5.5 on coding (TB 4.1, FrontierCode). `enabledProviders` is claude-only. No role change suggested. If browser/automation agent work matters, try it ad hoc.

## 2026-11-21
**Part 1**: no change. pi-catalog 19.1.0: all roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `gpt-6-luna-decisions` is a variant, not a newer version; `-fast`/effort suffixes skipped). No new OpenAI/Anthropic announcements found.

**Part 2** (report only; aggregator/blog figures, unverified):
- No new coding-model releases found for Nov 20–21. The most recent are still Gemini 4 Neon and MAI Code 2 / Flash (Nov 18) (https://af.net/realtime/ai-model-releases-november-2026/, https://local-ai-zone.github.io/blog/November_2026_AI_Model_Updates.html).
- Kimi K3.1 Pro: one blog reports Terminal-Bench 4.0 at 65.7%, vs GPT-6 Astra 58.2% (https://iotdigitaltwinplm.com/ai-coding-model-leaderboard-november-2026-swe-bench-verified-terminal-bench-aider-polyglot-scores-an/). Single source, harness not stated. Not directly comparable with Vals TB 4.0 (Fable 5.2 / Opus 5.5 65.15%).
- Terminal-Bench 4.1 was released Nov 9. The same leaderboard says SWE-bench Verified and Aider Polyglot have stopped taking new frontier submissions (same source as above).
- DeepSeek V4.1 Flash DeepSWE v1.1 is 74.2 (own harness, https://www.morphllm.com/best-open-source-llm) vs 77.0 (mini-SWE-v2, 11-16 entry). The two figures use different harnesses.
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-11-22
**Part 1**: no change. pi-catalog is still 19.1.0, the same as yesterday. All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `-pro` / `gpt-daybreak-*-latest` skipped). No new OpenAI/Anthropic announcements found.

**Part 2** (report only; vendor/aggregator figures, unverified):
- New (Nov 20): RadixArk DaisyRose-27B. It is an Apache 2.0 open-weight agentic coding model built on Qwen3.8-27B and trained with RL only. Terminal-Bench 4.1 is 12.0, reported as more than doubling the base model (https://www.marktechpost.com/2026/11/20/radixark-daisyrose-27b-agentic-model/). Small model, far below the frontier. Not in pi-catalog.
- New (Nov 20, lab-reported, aggregator summary): Thinking Machines Inkling 2 Mini. DeepSWE v1.1 is 48.2% and SWE-bench Verified is 79.2% (bash only) (https://fourweekmba.com/ai-model-benchmarks/). pi-catalog only has `inkling-2-small`, not Mini.
- AA Coding Agent Index: sources disagree on the leader. One says Gemini 4 Neon is #1 at 59 (as of Nov 20). Another snapshot (Nov 19) says Claude Code + Fable 5.2 (Xhigh) leads at 58.5% (https://benchlm.ai/benchmarks/aacodingagents, https://geotoolbox.ai/blog/best-ai-model). Treat these as roughly level.
- Official Terminal-Bench re-grade (Nov 9; TB 4.1 runs 5 trials per task): Opus 5.5 + Claude Code 65.8%, Sonnet 5.5 63.9% (https://www.benchleader.com/benchmarks/coding). Matches the Google table in the 11-20 entry.
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-11-23
**Part 1**: no change. pi-catalog 19.1.1: all roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `-fast` / effort suffixes / `gpt-daybreak-*-latest` skipped). No new OpenAI/Anthropic announcements found (no "GPT-6.3" or newer Claude).

**Part 2** (report only; vendor/aggregator figures, unverified):
- No new coding-model releases found for Nov 21–23. One tracker lists "Kimi K3.1 Pro Prime" (Nov 20), but no other source confirms the name; it may be a mix-up with K3.1 Pro / Highspeed (https://llmgateway.io/timeline).
- Terminal-Bench 4.1: GitHub Copilot Fusion Max (multi-model orchestration of Anthropic + OpenAI models, not a single model) at 71.2%, +5.4 pts over Claude Code + Opus 5.5 / Fable 5.2 (65.8%); Codex + GPT-6.2 Sol 61.5% (https://github.blog/changelog/2026-11-17-github-copilot-fusion-updates-more-availability-benchmarks-and-models, https://www.morphllm.com/best-ai-coding-agents-2026). It is a Copilot product mode, not available in omp. A Snorkel TB 4.1 page shows a very different scale (top ~20%), so scores across leaderboards are not comparable (https://snorkel.ai/leaderboard/terminal-bench/).
- DeepSWE 1.1 (llm-stats, updated Nov 22, 59 models): Meta Muse Wonder Full leads at 0.790; Muse Wonder 0.788 (self-reported, mini-SWE-agent harness), reported ahead of Opus 5.5 (https://llm-stats.com/benchmarks/deepswe-1.1, https://benchmarklist.com/models/meta-muse-wonder/). Muse Wonder (Oct 12) appears in pi-catalog compat rules (`muse-wonder`); Full is Muse Code-only. The older llm-stats DeepSWE (v1) page has Kimi K3.1 Pro on top at 0.755 (https://llm-stats.com/benchmarks/deepswe), which is a different version.
- No candidate available in omp is clearly stronger than current modelRoles. Muse Wonder is only marginally ahead on DeepSWE 1.1 by self-report; `enabledProviders` is claude-only, so no role change suggested.

## 2026-11-24
**Part 1**: no change. pi-catalog is still 19.1.1, the same as yesterday. All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-*` or newer claude ids; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `-pro` / `-fast` / effort suffixes skipped). No new OpenAI/Anthropic announcements found.

**Part 2** (report only; aggregator figures, unverified):
- One tracker lists Z.AI GLM-5.4 as released Nov 23 (https://benchlm.ai/benchmarks/terminal-bench). This is unconfirmed: a CometAPI page calls "GLM-5.4" a community label for a rumored successor with no spec sheet (https://www.cometapi.com/id/glm-5-4-coming-soon/). No benchmark scores. Not in pi-catalog.
- Snorkel's Terminal-Bench 4.1 board ranks Copilot Fusion (max) at 71.2% ±2.9, then Fable 5.2 at 65.8%, GPT-6.2 Astra 62.1%, GPT-6.2 Sol 61.5% and Gemini 4 Neon 61.2% (https://snorkel.ai/leaderboard/terminal-bench/). Neon is below Google's own 65.2% figure on the same version.
- No other new coding-model releases or DeepSWE / SWE-bench re-scores found for Nov 23–24.
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-11-25
**Part 1**: no change. pi-catalog 19.2.0 (new minor version): all roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-*`, `gpt-7*` or newer claude ids; mythos-5-2, haiku-5-5 are other families; `-wm` variants skipped). No new OpenAI/Anthropic announcements found; "Fable 5.5" / "Mythos 5.5" remain early-November leak reports only (https://cryptobriefing.com/anthropic-fable-5-5-openai-gpt-6-2-astra/).

**Part 2** (report only; vendor/secondary figures, unverified):
- New (Nov 24): Cognition SWE-2.1. Terminal-Bench 4.1 is reported at 50.0 (up from 24.2 for SWE-2), with a large ExploitBench gain; still behind Opus 5.5 (TB 4.1 65.8%) on coding rows. Vendor-reported, unaudited (https://orcarouter.ai/blog/cognition-swe-2-1-release). Windsurf/Devin-only, not in pi-catalog.
- New (Nov 24): PrismML Bonsai 2.5, a 27B on-device model built on Qwen3.8, Apache 2.0. SWE-bench Verified reportedly rises from 60.8 to 75.6 (https://9to5mac.com/2026/11/24/prismmls-bonsai-2-5-brings-better-coding-and-tool-use-to-on-device-ai). Small model, far below the frontier.
- Terminal-Bench 4.1 board unchanged at the top: Opus 5.5 65.76%, Sonnet 5.5 63.94% (https://www.benchlm.ai/benchmarks/terminal-bench-2, https://snorkel.ai/leaderboard/terminal-bench/). No new DeepSWE 1.1 / SWE-bench re-scores found; Epoch flags >20% of DeepSWE v1.1 tasks as flawed (https://epoch.ai/benchmarks/deepswe/review).
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-11-26
**Part 1**: no change. pi-catalog 19.2.1 (patch version): all roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-*`, `gpt-7*` or newer claude ids; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `gpt-daybreak-*-latest` skipped). No new OpenAI/Anthropic model announcements found; OpenAI's news is a shared ChatGPT+Codex usage meter starting in December, not a model (https://dev.to/hiroki-ii-ai/ai-daily-digest-november-26-2026-one-meter-for-chatgpt-and-codex-cognition-doubles-down-europe-2j0o).

**Part 2** (report only; vendor/secondary figures, unverified):
- New (Nov 25): Sakana AI Namazu Small, a 30B reasoning model built on Nemotron 3 Nano. Vendor-reported BrowseComp 73.5 and BrowseComp-plus 50.1. No SWE-bench, Terminal-Bench or DeepSWE scores. pi-catalog only has the generic `sakana/namazu` id through kilo/openrouter/vercel-ai-gateway; it is unclear whether that is Small (same source as above).
- Cognition SWE-2.1 (Nov 24, covered 11-25): adds a Lightning variant (Cerebras, ~600 tok/s) and a Cyber variant. It is built on Kimi K3 and is Devin-only, with no API (same source).
- Microsoft MAI Base 2 was described Nov 23 but has not been released.
- No new Terminal-Bench 4.1, DeepSWE 1.1 or SWE-bench re-scores found. TB 4.1 still has Opus 5.5 on top at 65.8% among single models (https://snorkel.ai/leaderboard/terminal-bench/).
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-11-27
**Part 1**: no change. pi-catalog is still 19.2.1, the same as yesterday. All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-*`, `gpt-7*` or newer claude ids; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `gpt-daybreak-*-latest` skipped). No new OpenAI/Anthropic model announcements found.

**Part 2** (report only; vendor/secondary figures, unverified):
- No new coding-model releases found for Nov 26–27. The coverage this week is follow-up on models already logged: Cognition SWE-2.1, which still trails Opus 5.5 on every benchmark (https://thenewstack.io/cognition-swe21-coding-model), and PrismML Bonsai 2.5 at SWE-bench Verified 75.6, with no independent reproduction yet (https://techtimes.com/articles/331569/20261126/local-ai-coding-model-jumps-608-756-swe-bench-verified-same-size-prismml-says.htm).
- One aggregator snippet mentions "Poolside Laguna S 2.1" at Terminal-Bench 2.1 70.2%. It is unconfirmed: Poolside release notes only list Laguna XS 2.1, from June (https://docs.poolside.ai/release-notes/overview). It is also an old TB version, not comparable.
- Terminal-Bench 4.1 top is unchanged: Opus 5.5 65.76%, Sonnet 5.5 63.94% (https://www.benchlm.ai/benchmarks/terminal-bench-2, https://snorkel.ai/leaderboard/terminal-bench/). No new DeepSWE 1.1 or SWE-bench re-scores found.
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-11-28
**Part 1**: no change. pi-catalog is still 19.2.1, the same as yesterday. All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-*`, `gpt-7*` or newer claude ids; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `-fast` / effort suffixes / `gpt-daybreak-*-latest` skipped). No new OpenAI/Anthropic model announcements found.

**Part 2** (report only; vendor/secondary figures, unverified):
- No new coding-model releases found for Nov 27–28 from any vendor (Google, xAI, Moonshot, Zhipu, DeepSeek, Qwen).
- Cognition SWE-2.1 follow-up coverage only (https://thenewstack.io/cognition-swe21-coding-model/, https://www.unite.ai/cognition-releases-swe-2-1-with-major-coding-and-cybersecurity-gains/): Cognition's own table has Terminal-Bench 4.1 SWE-2.1 50.0, Kimi K3.1 59.7, Opus 5.5 65.8. Nothing new.
- No new DeepSWE 1.1, Terminal-Bench 4.1 or SWE-bench re-scores found. The llm-stats DeepSWE 1.1 page snippet looks stale compared with the 11-23 entry (https://llm-stats.com/benchmarks/deepswe-1.1).
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-11-29
**Part 1**: no change. pi-catalog 19.3.0 (new minor version; `models.json` now uses a node-based format, so ids were taken from its node strings plus the `.kdl` rules). All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-*`, `gpt-7*` or newer claude ids; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `-fast` / `-healthcare` / effort suffixes / `gpt-daybreak-*-latest` skipped). No new OpenAI/Anthropic model announcements found.

**Part 2** (report only; aggregator figures, unverified):
- No new frontier coding-model releases found for Nov 28–29 from any vendor. xAI's Grok 4.8 rollout has slipped again; Grok 4.7 (Sep 21) is still the newest (https://local-ai-zone.github.io/blog/November_2026_AI_Model_Updates.html).
- One roundup lists "DeepSeekMath-V2" (Nov 27, Apache 2.0, built on V3.2-Exp-Base), but another November review says DeepSeek shipped no new model. Treat it as unconfirmed and likely a mix-up with an older release. It is math-focused and has no coding-benchmark scores (https://llm-stats.com/llm-updates, https://local-ai-zone.github.io/blog/November_2026_AI_Model_Updates.html).
- Terminal-Bench 4.1 top is unchanged since the Nov 10 snapshot: Opus 5.5 and Sonnet 5.5 lead among single models (https://www.benchlm.ai/benchmarks/terminal-bench-2). No new DeepSWE 1.1 or SWE-bench re-scores found.
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-11-30
**Part 1**: no change. pi-catalog 19.4.0 (new minor version). All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-*`, `gpt-7*` or newer claude ids; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `-pro` / `-fast` / `-healthcare` / effort suffixes skipped). No new OpenAI/Anthropic model announcements found for late November.

**Part 2** (report only; vendor/secondary figures, unverified):
- Not logged before (Nov 26): Sber open-sourced GigaChat 4 (708B-A41B, MIT, 1M context). Vendor-reported SWE-bench Verified 80.89 and Terminal-Bench 2.0 71.26 (https://ashutoshai.com/ai-compass/2026/11/27/). TB 2.0 is an old version, not comparable with TB 4.1. The model is not in pi-catalog.
- No new coding-model releases found for Nov 29–30 from any vendor.
- Terminal-Bench 4.1 is unchanged since the Nov 10 snapshot: Opus 5.5 65.76%, Sonnet 5.5 63.94%, GPT-6.1 Sol 60.91% (https://www.benchlm.ai/benchmarks/terminal-bench-2). No new DeepSWE 1.1 or SWE-bench re-scores found. The aggregators still disagree with each other on DeepSWE 1.1 (https://llm-stats.com/benchmarks/deepswe-1.1, https://www.developersdigest.tech/benchmarks/deepswe).
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-12-01
**Part 1**: no change. pi-catalog is still 19.4.0, the same as yesterday. All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-*`, `gpt-7*` or newer claude ids; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `-pro` / `-fast` / `-batch` / effort suffixes skipped). No new OpenAI/Anthropic model announcements found for Nov 30 – Dec 1.

**Part 2** (report only; vendor/secondary figures, unverified):
- Not logged before: Reflection AI Beam (501B-A23B MoE, Apache 2.0, announced in October). Its technical report is now on arXiv (https://arxiv.org/pdf/2611.26358). Secondary sources give SWE-bench Verified 80.9–81.6 and SWE-bench Pro 66.1. The launch table's 77.2 is on a "v2-Hard" variant, so it is not comparable (https://benchmarklist.com/models/reflection-beam-1.0-501b-a23b/, https://techcrunch.com/2026/10/05/reflection-debuts-beam-a-open-weight-ai-model-to-rival-chinese-models-at-lower-compute-cost/). By Reflection's own figures it trails Kimi K3. pi-catalog has it as `reflection/beam` via third-party gateways. It is not a candidate.
- No new coding-model releases found for Nov 30 – Dec 1 from any vendor.
- Terminal-Bench 4.1 has no entries newer than the Nov 10 snapshot: Opus 5.5 65.76%, Sonnet 5.5 63.94%, GPT-6.1 Sol 60.91% (https://www.benchlm.ai/benchmarks/terminal-bench-2). No new DeepSWE 1.1 or SWE-bench re-scores found.
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-12-02
**Part 1**: no change. pi-catalog 19.4.1 (patch version). All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-*`, `gpt-7*` or newer claude ids; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `-pro` / `-fast` / `-healthcare` / effort suffixes skipped). No new OpenAI/Anthropic model announcements found for Dec 1–2.

**Part 2** (report only; vendor-reported figures, unverified):
- New (Dec 1, re:Invent): Amazon Ergo is Amazon's first open-weight model, licensed under the Amazon Ergo Open-Weights License. It is a 1.1T-A55B MoE with 1M context and is text-only. It is on Bedrock and SageMaker at $1/$3 per M tokens, and the weights are on Hugging Face. Amazon reports Terminal-Bench **4.0** 46.2%, Terminal-Bench Science 0.1 21.3%, DeepSWE (version unstated) 74.2% pass@1, FrontierSWE v2 31.5 (top among open-weights models), AutomationBench-AA 70.0 and GDPval-AA 86.2 (https://dataconomy.com/2026/12/02/amazon-launches-open-weights-ergo-ai-model/, https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/, https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html). TB 4.0 is not comparable to TB 4.1, but even so it is far behind Opus 5.5's 65.8% on 4.1. The DeepSWE version is unstated, so not comparable. Ergo is not in pi-catalog 19.4.1. Not a candidate.
- No other new coding-model releases found for Dec 1–2 (Google, xAI, Moonshot, Zhipu, DeepSeek, Qwen).
- Terminal-Bench 4.1 has no entries newer than the Nov 10 snapshot: Opus 5.5 65.76%, Sonnet 5.5 63.94%, GPT-6.1 Sol 60.91% (https://www.benchlm.ai/benchmarks/terminal-bench-2, https://snorkel.ai/leaderboard/terminal-bench/). No new DeepSWE 1.1 or SWE-bench re-scores found.
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-12-03
**Part 1**: no change. pi-catalog 19.4.2 (patch version). All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-*`, `gpt-7*` or newer claude ids; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `-pro` / `-fast` / `-healthcare` / `-batch` / effort suffixes skipped). No new OpenAI/Anthropic model announcements found for Dec 2–3.

**Part 2** (report only; vendor/secondary figures, unverified):
- New (Dec 3): MiniMax M4, open weights, 2.74T-A66B MoE, 1M context. Vals AI: Terminal-Bench **4.0** 44.95% (#19 of 72), and it uses about 2.6x as many tokens as Fable 5.2. On the Vals Index it is the #1 open-weight model, 0.8 pts above Kimi K3.1 Pro (https://www.vals.ai/models/minimax_MiniMax-M4, https://x.com/ValsAI/status/2128508889452916998). One blog lists Terminal-Bench **4.1** 56.6, versus Kimi K3.1 Pro 68.2, and SWE-Marathon v1.2 44.0, versus Fable 5.2 73.3 (https://cellcog.ai/blog/minimax-m4/). Neither the TB 4.1 figure nor any SWE-bench Pro score is confirmed by MiniMax. pi-catalog 19.4.2 has `minimax/minimax-m4` through gateways. It trails Opus 5.5 (TB 4.1 65.8%), so it is not a candidate.
- Amazon Ergo follow-up coverage: one outlet headlines it as topping Opus 5.5 and GPT-6 Astra on DeepSWE, using Amazon's 74.2% with the version unstated (https://xenospectrum.com/en/amazon-ergo-coding-benchmarks/). The comparison is vendor-run and not version-matched. Ergo is still not in pi-catalog.
- Terminal-Bench 4.1: Snorkel still has Opus 5.5 on top among single models at 65.76% (https://snorkel.ai/leaderboard/terminal-bench/). Copilot Fusion Max at 71.2% is multi-model orchestration and was already logged (https://capitalandcompute.net/blog/terminal-bench-4-1/). No new DeepSWE 1.1 or SWE-bench re-scores found.
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-12-04
**Part 1**: no change. pi-catalog 19.4.3 (patch version). All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-*`, `gpt-7*` or newer claude ids; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `-pro` / `-fast` / `-healthcare` / `-batch` / effort suffixes skipped). No new OpenAI/Anthropic model announcements found for Dec 3–4. A tracker entry for "GPT-6.2 Cyber" (Dec 1) is unconfirmed; OpenAI's newest cyber model is GPT-6 Cyber (Nov 5) (https://www.orcarouter.ai/id/blog/gpt-6-2-cyber-at-the-frontier-no-show). A tracker also reports Anthropic delaying pretraining of its next frontier Claude by six weeks (https://llmgateway.io/timeline), unverified.

**Part 2** (report only; vendor/secondary figures, unverified):
- Update on the 11-23 "unconfirmed" item: Z.ai GLM-5.4 is now confirmed as released Nov 23. It is a 750B Loop Transformer (GLM-5 base's 28 layers run twice), with vision and 1M context, on the GLM Coding Plan / Z.ai Chat / ZCode. Open-weights status is unclear and no official SWE-bench / Terminal-Bench scores are published yet. Hands-on reviews note overly long reasoning in max mode (https://www.technology.org/2026/11/25/zhipu-glm-5-4-loop-transformer-vision-1m-context/, https://kongchang.com/en/articles/glm-5-4-hands-on-loop-transformer-architecture-debuts-performance-comes-with-a-cost). Not in pi-catalog 19.4.3. Not a candidate.
- Artificial Analysis Terminal-Bench **4.1** page (undated): Kimi K3.1 Pro 68.2%, GPT-6.2 Astra (xhigh) 66.2% (https://artificialanalysis.ai/evaluations/terminalbench-4-1). This differs from Snorkel/BenchLM (Opus 5.5 65.76% leads single models; https://snorkel.ai/leaderboard/terminal-bench/, https://www.benchlm.ai/benchmarks/terminal-bench-2), so harnesses differ. Gaps are within about 2–3 pts, so nothing is clearly stronger. Kimi is not usable under the claude-only `enabledProviders`.
- No other new coding-model releases found for Dec 3–4 (Google, xAI, Moonshot, DeepSeek, Qwen). A tracker's "DeepSeek V4.1 Flash, Dec 3" entry appears to be the older 1017 update, not a new model (https://llmgateway.io/timeline). No new DeepSWE 1.1 or SWE-bench re-scores found.
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-12-05
**Part 1**: no change. pi-catalog 19.4.4 (patch version). All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-*`, `gpt-7*` or newer claude ids; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `-pro` / `-fast` / `-healthcare` / `-batch` / effort suffixes skipped). No new OpenAI/Anthropic model announcements found for Dec 4–5.

**Part 2** (report only; vendor/secondary figures, unverified):
- New (Dec 4): Alibaba Qwen4-35B-A3B, open weights (reportedly Apache 2.0), small MoE that runs locally in about 18 GB. Alibaba reports DeepSWE (version unstated) 61.8, versus Qwen3.8-Flash-Next 58.7. Artificial Analysis reportedly ranks it #1 of 17 open-weight models in its size class (https://notebookcheck.net/Qwen4-Alibaba-s-free-AI-model-runs-locally-on-18-GB-of-memory.1469041.0.html, https://akitaonrails.com/en/2026/12/04/llm-open-source-benchmark-qwen-4-35b-the-new-champion/). No SWE-bench or Terminal-Bench 4.1 scores yet. Not in pi-catalog 19.4.4 (only `qwen4-max`). Small-model class, not a candidate.
- pi-catalog 19.4.4 now includes Amazon Ergo 1.0 (`amazon/ergo-1.0`, `amazon-fmr/ergo`) and GLM-5.4, both through gateways. Neither is clearly stronger than current roles (Ergo TB **4.0** 46.2% vs Opus 5.5 TB 4.1 65.8%), and neither provider is in the claude-only `enabledProviders`.
- MiniMax M4 follow-up: early evaluations say it is strong on finance/design but trails top closed models on coding/agent benchmarks; Code Arena WebDev 1,731, top among open models (https://cryptobriefing.com/minimax-m4-ai-model-benchmarks-launch/).
- Terminal-Bench 4.1: no entries newer than the Nov 10 snapshot; Snorkel still reports a 12.1%–65.8% range with Opus 5.5 on top among single models (https://snorkel.ai/blog/terminal-bench-4-1-hardens-the-verifiers-behind-the-scores/, https://snorkel.ai/leaderboard/terminal-bench/). No new DeepSWE 1.1 or SWE-bench re-scores found.
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-12-06
**Part 1**: no change. pi-catalog 19.4.6 (patch version). All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-*`, `gpt-7*` or newer claude ids; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `-pro` / `-fast` / `-healthcare` / `-batch` / effort suffixes skipped). No new OpenAI/Anthropic model announcements found for Dec 5–6.

**Part 2** (report only; vendor/secondary figures, unverified):
- Not logged before (Dec 2): Recursive Flint 1.1, open weights (Apache 2.0), 39.8B-A2.5B MoE coding-agent model that runs on a laptop. Recursive reports SWE-bench Verified 76.6 (Flint 1.0: 74.2) and SWE-bench Pro **v2** 91.5 (1.0: 89.7), using mini-swe-agent; Terminal-Bench run on Terminus 2 (https://ollama.com/library/flint-1.1, https://www.mindstudio.ai/blog/flint-1-1-coding-agent-model, https://tech-insider.org/flint-ai-coding-model-swe-bench-2026/). The Pro v2 figure is vendor-only and not comparable to other SWE-bench Pro versions. pi-catalog 19.4.6 has Flint 1.1 through gateways (`recursive/flint-*`). Small-model class, not a candidate.
- MiniMax M4 follow-up: one app-build suite ranks it #3 of 21 (37.1/60), but a tracker says it trails top closed models by 25+ pts on long-horizon coding (https://everybench.iantrider.com/new/).
- No other new coding-model releases found for Dec 5–6 (Google, xAI, Moonshot, Zhipu, DeepSeek, Qwen). Ai2 MolmoWeb 2 (visual web agents, 4B/9B/27B) is listed for December (https://www.nocode.mba/ai-release-tracker/2026/12); no comparable agentic scores.
- Terminal-Bench 4.1: no entries newer than the Nov 10 snapshot; Opus 5.5 65.76% still tops single models (https://www.benchlm.ai/benchmarks/terminal-bench-2, https://snorkel.ai/leaderboard/terminal-bench/). No new DeepSWE 1.1 or SWE-bench re-scores found.
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-12-07
**Part 1**: no change. pi-catalog 19.4.8 (patch version). All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-*`, `gpt-7*` or newer claude ids anywhere in the package; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `-fast` / `-batch` / `:thinking` / `*-latest` skipped). No new OpenAI/Anthropic model announcements found for Dec 6–7.

**Part 2** (report only; aggregator data, unverified):
- No new coding/agent-model releases found for Dec 5–7. BenchLM's December list has only Cohere Transcribe 2 (Dec 7, speech) after Qwen4-35B-A3B (Dec 4) (https://benchlm.ai/model-updates/releases/december-2026). LLM Gateway lists Dec 5 "abliterated" community variants of Kimi K3.1 Pro / Amazon Ergo / DeepSeek V4.1 Flash, which are not vendor releases (https://llmgateway.io/timeline/2026).
- Not logged before: Google Gemini 4 Live / Live Translate (Dec 2) are realtime voice models with no coding/agent scores (same BenchLM source). Not a candidate.
- Terminal-Bench 4.1: no entries newer than Copilot Fusion (max) 71.2% (Nov 17, multi-model) and Opus 5.5 65.8% (single model) (https://snorkel.ai/leaderboard/terminal-bench/). No new DeepSWE 1.1 or SWE-bench re-scores found (https://www.datacamp.com/blog/deep-swe).
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-12-08
**Part 1**: no change. pi-catalog 19.4.9 (patch version). All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-*`, `gpt-7*` or newer claude ids anywhere in the package; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `gpt-daybreak-*-latest` skipped). No new OpenAI/Anthropic model announcements found for Dec 7–8.

**Part 2** (report only):
- Terminal-Bench **4.1** (Snorkel) now has independent entries for two models we had only vendor figures for: GLM 5.4 at 44.2% ±3.4 (rank 21, max, Claude Code harness) and Amazon Ergo 1.0 at 33.9% ±3.8 (rank 29, max, mini-swe-agent) (https://snorkel.ai/leaderboard/terminal-bench/). Both are far below Opus 5.5 / Fable 5.2 at 65.8%. Not candidates.
- Terminal-Bench 4.1 top of board unchanged: Copilot Fusion (max, multi-model) 71.2%; Opus 5.5 65.8%; Fable 5.2 65.8%; Gemini 4 Carbon 64.5%; Sonnet 5.5 63.9%; GPT-6.2 Astra 62.1%; GPT-6.2 Sol 61.5% (same source).
- No new coding/agent-model releases found for Dec 7–8. BenchLM adds Subquadratic SubQ Snap 1.3 (Dec 7), a decision/classification model with no coding/agent scores (https://benchlm.ai/model-updates/releases/december-2026). Not a candidate.
- No new DeepSWE 1.1 or SWE-bench re-scores found (https://www.datacamp.com/blog/deep-swe, https://labs.scale.com/leaderboard/swe_bench_pro_public).
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-12-09
**Part 1**: no change. pi-catalog 19.4.9 (same as yesterday). All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-*`, `gpt-7*`, `claude-opus-5-6+` / `claude-fable-5-3+` anywhere in the package; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `gpt-daybreak-*-latest` skipped). No new OpenAI/Anthropic model announcements found for Dec 8–9.

**Part 2** (report only):
- New releases Dec 7–8 per BenchLM (https://benchlm.ai/model-updates/releases/december-2026): InclusionAI Ling 3.2 Flash (Dec 7, 1M ctx; only an aggregate index 32.7, no SWE-bench/TB score; https://www.siliconreport.com/benchmarks/models/ling-3-2-flash), Meta Muse Ember 1.1 (Dec 8; small-tier model, Meta compares it against Haiku 5.5 / GPT-6 Luna; no version-matched 1.1 coding scores found; Muse Ember (Max) AA Intelligence Index 36, https://artificialanalysis.ai/models/releases/muse-ember), plus non-coding releases (Google Nano Banana 3 image, Qwen-Audio-3.1). None are candidates.
- Terminal-Bench **4.1** (Snorkel) top of board unchanged: Copilot Fusion (max, multi-model) 71.2%; Opus 5.5 65.8%; Fable 5.2 65.8%; Gemini 4 Carbon 64.5%; Sonnet 5.5 63.9%; GPT-6.2 Astra 62.1%; GPT-6.2 Sol 61.5%; Gemini 4 Neon 61.2% (https://snorkel.ai/leaderboard/terminal-bench/). No new December entries besides GLM 5.4 / Ergo 1.0 (already logged).
- BenchLM December rankings frozen Dec 2: Fable 5.2 #1 overall (93.2) (https://benchlm.ai/monthly-rankings/2026-12).
- No new DeepSWE 1.1 or SWE-bench re-scores found.
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-12-10
**Part 1**: no change. pi-catalog 19.4.11 (patch version). All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-*`, `gpt-7*`, `claude-opus-5-6+` / `claude-fable-5-3+` / `claude-sonnet-5-6+` anywhere in the package; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `-pro` / `-fast` / `gpt-daybreak-*-latest` skipped). No new OpenAI/Anthropic model announcements found for Dec 9–10.

**Part 2** (report only):
- Terminal-Bench **4.1** (Snorkel) has a new independent entry: Meta Muse Ember 1.1 at 47.3% ±3.6 (rank 18, Muse Code agent, Dec 7) (https://snorkel.ai/leaderboard/terminal-bench/). Small-tier model, far below Opus 5.5 / Fable 5.2 at 65.8%. Not a candidate.
- Terminal-Bench 4.1 top of board unchanged: Copilot Fusion (multi-model) 71.2%; Opus 5.5 65.8%; Fable 5.2 65.8%; Gemini 4 Carbon 64.5%; Sonnet 5.5 63.9%; GPT-6.2 Astra 62.1%; GPT-6.2 Sol 61.5% (same source).
- New releases Dec 8–9 per BenchLM (https://benchlm.ai/model-updates/releases/december-2026): InternLM Sage Evolve 35B, Nex N3-266B-Base, Nanbeige4.3-3B, Familiar-1 (Dec 8); Midjourney V9, Ideogram 4.6, SkyAudio-V1 (Dec 9, media). None have SWE-bench, Terminal-Bench or DeepSWE scores. None are candidates.
- No new DeepSWE 1.1 or SWE-bench re-scores found.
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-12-11
**Part 1**: no change. pi-catalog 19.5.0 (minor version). All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-*`, `gpt-7*`, `claude-opus-5-6+` / `claude-fable-5-3+` / `claude-sonnet-5-6+`; `claude-opus-5-11` appears only as a CHANGELOG example, `claude-*-5-1m` are 1M-context variants of old ids; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `gpt-daybreak-*-latest` skipped). No new OpenAI/Anthropic model announcements found for Dec 10–11.

**Part 2** (report only):
- New releases Dec 10–11 per BenchLM (https://benchlm.ai/model-updates/releases/december-2026): Grafana Labs Gavel-1 (Flash/Nano, open weights) and O11y-1 Flash, Zyphra ZAYA1.5-8B-Diffusion, Google Gemini Transcribe 1 / Transcribe Live 1, Tether QVAC TranscribePsy2, Kakao Kanana-2-o-1.3b. None have SWE-bench, Terminal-Bench or DeepSWE scores. None are candidates.
- Terminal-Bench **4.1** (Snorkel) unchanged: Copilot Fusion (multi-model) 71.2%; Opus 5.5 65.8%; Fable 5.2 65.8%; Gemini 4 Carbon 64.5%; Sonnet 5.5 63.9%; GPT-6.2 Astra 62.1%; GPT-6.2 Sol 61.5%. Only December entries are still Muse Ember 1.1 47.3%, GLM 5.4 44.2%, Ergo 1.0 33.9% (https://snorkel.ai/leaderboard/terminal-bench/).
- No new DeepSWE 1.1 or SWE-bench Pro re-scores found (https://www.datacamp.com/blog/deep-swe, https://labs.scale.com/leaderboard/swe_bench_pro_public).
- No candidate available in omp is clearly stronger than current modelRoles.

## 2026-12-12
**Part 1**: no change. pi-catalog 19.5.1 (patch version, published Dec 11 18:08 UTC). All roles are already the newest in their family that omp knows (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-astra, gpt-6.2-sol, gpt-6-luna). **OpenAI released GPT-6.3 Astra on Dec 11** (API id `gpt-6.3-astra`, rolling out in ChatGPT/Codex) (https://www.cnbc.com/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html, https://developers.openai.com/api/docs/guides/latest-model). It is not yet in pi-catalog 19.5.1: no `gpt-6.3-*` in models.json or openai-codex.kdl. The `plan` role should move from `gpt-6.2-astra` to `gpt-6.3-astra` once the catalog adds it. No new Anthropic models (an Opus/Sonnet 5.6 rumor is unconfirmed, https://fourweekmba.com/?p=335622).

**Part 2** (report only):
- GPT-6.3 Astra, vendor figures (https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/1429732): Terminal-Bench **4.1** 67.3% vs Opus 5.5 / Fable 5.2 65.8%, Gemini 4 Neon 61.2%; Terminal-Bench-Science 78.9% (Fable 5.2 74.6%); FrontierCode-AA 2.0 48.4% (Fable 5.2 48.8%); Vals Index v2.3 71.7% (Fable 5.2 70.4%). OpenAI claims about 1/10 of Fable's cost per task on TB 4.1. Price unchanged ($8/$40 per M tokens). No SWE-bench / DeepSWE figures given.
- Artificial Analysis, independent (https://artificialanalysis.ai/models/gpt-6-3-astra): Intelligence Index 64 (max), #2 of 111 (Fable 5.2 64.8 per OpenAI's table). Persistent setting: Terminal-Bench 4.1 63.6%, AutomationBench-AA 74.8%, FrontierCode-AA 2.0 48.1%. Independent TB 4.1 is below the vendor 67.3%. Not yet on Snorkel's TB 4.1 board.
- Terminal-Bench **4.1** (Snorkel) unchanged: Copilot Fusion (multi-model) 71.2%; Opus 5.5 65.8%; Fable 5.2 65.8%; Gemini 4 Carbon 64.5%; Sonnet 5.5 63.9%; GPT-6.2 Astra 62.1% (https://snorkel.ai/leaderboard/terminal-bench/).
- Other Dec 11 releases (Cloudflare Clef 2, Kakao Kanana-2-o-1.3b) have no coding/agent scores (https://benchlm.ai/model-updates/releases/december-2026). No new DeepSWE 1.1 or SWE-bench re-scores found.
- Candidate: GPT-6.3 Astra is a same-family upgrade for `plan`, so Part 1 will apply it automatically once omp's catalog has it. The vendor figures put it roughly level with or slightly above Fable 5.2 / Opus 5.5 on TB 4.1, but the independent figure is lower. No cross-family role change suggested.

## 2026-12-13
**Part 1**: **`plan`: `openai-codex/gpt-6.2-astra` → `openai-codex/gpt-6.3-astra`.** pi-catalog 19.6.0 (minor version, published Dec 13 02:27 UTC) adds `gpt-6.3-astra` to openai-codex (models.json + openai-codex.kdl; `-wm` / `-fast` variants skipped). All other roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.2-sol, gpt-6-luna). No new anthropic ids (no `claude-opus-5-6+` / `claude-fable-5-3+` / `claude-sonnet-5-6+`). No new Anthropic announcement found for Dec 12–13.

**Part 2** (report only):
- GPT-6.3 Astra, Artificial Analysis (independent, Intelligence Index v5.0.2) (https://artificialanalysis.ai/models/gpt-6-3-astra): Intelligence Index 64 (max), #2 of 111. Persistent variant: Terminal-Bench 4.1 63.6%, Terminal-Bench-Science 0.1 79.0%, AutomationBench-AA 74.8%, FrontierCode-AA 2.0 48.1%. Unchanged since yesterday.
- Terminal-Bench **4.1** (Snorkel) unchanged, and GPT-6.3 Astra is not on it yet: Copilot Fusion (multi-model) 71.2%; Opus 5.5 65.8%; Fable 5.2 65.8%; Gemini 4 Carbon 64.5%; Sonnet 5.5 63.9%; GPT-6.2 Astra 62.1%; GPT-6.2 Sol 61.5% (https://snorkel.ai/leaderboard/terminal-bench/).
- No new releases on Dec 12–13 per BenchLM. The last entries are from Dec 11: GPT-6.3 Astra, Cloudflare Clef 2, Kakao Kanana-2-o-1.3b (https://benchlm.ai/model-updates/releases/december-2026).
- No new DeepSWE 1.1 or SWE-bench Pro re-scores found, and GPT-6.3 Astra has no DeepSWE score yet (https://www.developersdigest.tech/models/best-for/coding).
- No cross-family candidate is clearly stronger than current modelRoles.

## 2026-12-14
**Part 1**: no change. pi-catalog 19.6.1 (patch version, published Dec 14 07:18 UTC). All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.3-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-sol` / `gpt-6.3-luna` / `gpt-7*`, no `claude-opus-5-6+` / `claude-fable-5-3+` / `claude-sonnet-5-6+`; mythos-5-2, haiku-5-5, gpt-6.1-terra are other families; `-wm` / `-fast` / `gpt-daybreak-*-latest` skipped). No new Anthropic/OpenAI model announcements found for Dec 13–14 (https://www.anthropic.com/news).

**Part 2** (report only):
- Terminal-Bench **4.1** (Snorkel) now lists **GPT-6.3 Astra at 68.2% ±2.1 (rank 2, Codex, max)**, ahead of Opus 5.5 / Fable 5.2 at 65.8%. Only Copilot Fusion (multi-model) at 71.2% is higher (https://snorkel.ai/leaderboard/terminal-bench/). This is above OpenAI's own 67.3%, while Artificial Analysis still has 63.6% (persistent setting) (https://artificialanalysis.ai/models/gpt-6-3-astra). The `plan` role is already on it.
- **DeepSeek V4.1 Flash 1214** (Dec 14, API alias `deepseek-flash`; omp's catalog has the `deepseek-flash` alias) (https://api-docs.deepseek.com/updates). Vendor figures, Claude Code harness: Terminal-Bench 4.1 61.1, OSWorld V2.1 83.3, Terminal-Bench-Science 0.1 46.5. That is below Opus 5.5 / Fable 5.2 / GPT-6.3 Astra on TB 4.1, with no independent scores yet. It adds parallel tool calls and is cheap, but it is not a candidate.
- Other entries on the Terminal-Bench 4.1 top of board are unchanged: Gemini 4 Carbon 64.5%; Sonnet 5.5 63.9%; GPT-6.2 Astra 62.1%; GPT-6.2 Sol 61.5% (same source).
- BenchLM lists no other releases for Dec 12–14 (https://benchlm.ai/model-updates/releases/december-2026). No new DeepSWE 1.1 or SWE-bench Pro re-scores found.
- No cross-family candidate is clearly stronger than current modelRoles.

## 2026-12-15
**Part 1**: no change. pi-catalog 19.6.1 (no new version since Dec 14 07:18 UTC). All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.3-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-sol` / `gpt-6.3-luna` / `gpt-7*`, no `claude-opus-5-6+` / `claude-fable-5-3+` / `claude-sonnet-5-6+`). Anthropic newsroom has an untitled Dec 15 "Announcements" item, but there is no new model on its model list (latest: Fable 5.2 / Mythos 5.2, Nov 9) (https://www.anthropic.com/news). No new OpenAI model found for Dec 14–15 (still no GPT-6.3 Sol/Luna).

**Part 2** (report only):
- Terminal-Bench **4.1** (Snorkel) unchanged since yesterday: Copilot Fusion (multi-model) 71.2%; GPT-6.3 Astra 68.2% (Codex, rank 2); Opus 5.5 65.8%; Fable 5.2 65.8%; Gemini 4 Carbon 64.5%; Sonnet 5.5 63.9%; GPT-6.2 Astra 62.1%; GPT-6.2 Sol 61.5%. No new December entries (https://snorkel.ai/leaderboard/terminal-bench/).
- BenchLM lists no releases for Dec 13 or 15. The only one is DeepSeek V4.1 Flash 1214 (Dec 14) (https://benchlm.ai/model-updates/releases/december-2026). It still has no independent TB 4.1 / SWE-bench / DeepSWE score; the vendor TB 4.1 figure of 61.1 is as logged yesterday. Not a candidate.
- No new DeepSWE 1.1 or SWE-bench Pro re-scores found.
- Other Anthropic news (product, not a model): Claude Duet agent on Opus 5.5 (Dec 11) (https://en.sedaily.com/business/2026/12/11/anthropic-joins-ai-agent-race-with-launch-of-claude-duet).
- No cross-family candidate is clearly stronger than current modelRoles.

## 2026-12-16
**Part 1**: no change. pi-catalog 19.7.0 (minor version, published Dec 15 20:39 UTC). All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.3-astra, gpt-6.2-sol, gpt-6-luna). No new same-family anthropic/openai-codex ids (no `gpt-6.3-sol` / `gpt-6.3-luna` / `gpt-7*`, no `claude-opus-5-6+` / `claude-fable-5-3+` / `claude-sonnet-5-6+`; `claude-opus-5-11` is still only a CHANGELOG example; `-wm` / `-fast` / `-1m` / `-healthcare` / `gpt-daybreak-*-latest` skipped). The Anthropic newsroom has no new model: its Dec 15–16 items are a policy post, a threat-intel post and an Arm hardware post. The latest models are still Fable 5.2 / Mythos 5.2 (Nov 9) (https://www.anthropic.com/news). No new OpenAI model found (still no GPT-6.3 Sol/Luna).

**Part 2** (report only):
- Vals.ai Terminal-Bench **4.1** (Mini-SWE-agent harness, updated Dec 14) has **GPT-6.3 Astra 1st at 71.72%**. Then Fable 5.2 66.16%, GPT-6.2 Astra 65.66%, Gemini 4 Carbon 64.14%, **Kimi K3.1 Pro 64.14%**, Gemini 4 Neon 63.64%, Sonnet 5.5 63.64%, Opus 5.5 62.12%, GPT-6.2 Sol 58.08% (https://www.vals.ai/benchmarks/terminal-bench-4-1). This is a different harness from Snorkel's, so the two boards' scores aren't comparable. Kimi K3.1 Pro is level with Gemini 4 Carbon but below Fable 5.2 / GPT-6.3 Astra, so it is not a candidate.
- Snorkel Terminal-Bench **4.1** is unchanged and has no Dec 14–16 entries: Copilot Fusion 71.2%; GPT-6.3 Astra 68.2%; Opus 5.5 65.8%; Fable 5.2 65.8%; Gemini 4 Carbon 64.5%; Sonnet 5.5 63.9% (https://snorkel.ai/leaderboard/terminal-bench/).
- BenchLM lists no releases for Dec 15–16. The last entry is DeepSeek V4.1 Flash 1214 (Dec 14), still without independent coding/agent scores (https://benchlm.ai/model-updates/releases/december-2026).
- No new DeepSWE 1.1 or SWE-bench Pro re-scores found.
- No cross-family candidate is clearly stronger than current modelRoles. GPT-6.3 Astra (already the `plan` model) now leads on both TB 4.1 boards.

## 2026-12-17
**Part 1**: no change. pi-catalog 19.7.1 (patch version, published Dec 17 05:37 UTC; the only addition is Xiaomi MiMo TTS). The `models.json` format changed (it now has a compressed `providers` list), so this run scanned every id in the file plus the anthropic/openai-codex `.kdl` files. All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.3-astra, gpt-6.2-sol, gpt-6-luna). No new same-family ids (no `gpt-6.3-sol` / `gpt-6.3-luna` / `gpt-7*`, no `claude-opus-5-6+` / `claude-fable-5-3+` / `claude-sonnet-5-6+`). The Anthropic newsroom has no new model: its latest item is the Arm hardware post (Dec 16), and the newest models are still Fable 5.2 / Mythos 5.2 (Nov 9) (https://www.anthropic.com/news). No new OpenAI model found (still no GPT-6.3 Sol/Luna).

**Part 2** (report only):
- **Google Gemini Titanium** (Dec 16) is a cybersecurity model. Access is restricted to vetted partners through Fairwind Beacon and it is not generally available, so it is not in omp. Vendor figures: SEC-bench Pro 92.2% (Gemini 4 Neon 90.5%). It has no SWE-bench, Terminal-Bench or DeepSWE scores (https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html, https://cyberscoop.com/google-debuts-gemini-titanium-ai-cyber-defense-fairwind-beacon/). Not a candidate.
- Google Gemini Decision 2 (Dec 15) has no coding or agent scores (https://benchlm.ai/model-updates/releases/december-2026).
- Snorkel Terminal-Bench **4.1** is unchanged and has no Dec 15–17 entries: Copilot Fusion 71.2%; GPT-6.3 Astra 68.2%; Opus 5.5 65.8%; Fable 5.2 65.8%; Gemini 4 Carbon 64.5%; Sonnet 5.5 63.9%; GPT-6.2 Astra 62.1% (https://snorkel.ai/leaderboard/terminal-bench/).
- Vals.ai Terminal-Bench **4.1** (Mini-SWE-agent) is unchanged, last updated Dec 14: GPT-6.3 Astra 71.72%; Fable 5.2 66.16%; GPT-6.2 Astra 65.66%; Gemini 4 Carbon / Kimi K3.1 Pro 64.14% (https://www.vals.ai/benchmarks/terminal-bench-4-1).
- No new DeepSWE 1.1 or SWE-bench Pro re-scores found.
- No cross-family candidate is clearly stronger than current modelRoles.

## 2026-12-18
**Part 1**: no change. pi-catalog 19.8.2 (19.8.0 / 19.8.1 / 19.8.2 all published Dec 18 UTC). These releases add the omp pass (`stencil`) provider, jev-1.16 judge models and compat fixes. They add no new same-family anthropic/openai-codex ids. All roles are already the newest in their family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.3-astra, gpt-6.2-sol, gpt-6-luna). There is still no `gpt-6.3-sol` / `gpt-6.3-luna` / `gpt-7*`, and no `claude-opus-5-6+` / `claude-fable-5-3+` / `claude-sonnet-5-6+`. The Anthropic newsroom has no new model: its Dec 17 item is "Introducing Claude Conjectures", a research catalog and grant program. The latest models are still Fable 5.2 / Mythos 5.2 (Nov 9) (https://www.anthropic.com/news). No new OpenAI model was found (still no GPT-6.3 Sol/Luna).

**Part 2** (report only):
- Snorkel Terminal-Bench **4.1** is unchanged and has no Dec 15–18 entries: Copilot Fusion 71.2%; GPT-6.3 Astra 68.2%; Opus 5.5 65.8%; Fable 5.2 65.8%; Gemini 4 Carbon 64.5%; Sonnet 5.5 63.9%; GPT-6.2 Astra 62.1%; GPT-6.2 Sol 61.5% (https://snorkel.ai/leaderboard/terminal-bench/).
- Vals.ai Terminal-Bench **4.1** (Mini-SWE-agent) was refreshed Dec 17, and the top 9 is unchanged: GPT-6.3 Astra 71.72%; Fable 5.2 66.16%; GPT-6.2 Astra 65.66%; Gemini 4 Carbon / Kimi K3.1 Pro 64.14%; Opus 5.5 62.12%. "Wonder Full" is #10 at 56.57%, so it is not a candidate (https://www.vals.ai/benchmarks/terminal-bench-4-1).
- BenchLM lists no releases for Dec 17–18. The last entry is Gemini Titanium (Dec 16, cyber, restricted) (https://benchlm.ai/model-updates/releases/december-2026).
- No new DeepSWE 1.1 or SWE-bench Pro re-scores were found.
- No cross-family candidate is clearly stronger than the current modelRoles.

## 2026-12-19
**Part 1**: no change. pi-catalog is at 19.8.4 (19.8.3 published Dec 19 05:07 UTC and 19.8.4 at 07:26 UTC). These releases add no same-family anthropic or openai-codex ids. Every role is already on the newest model in its family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.3-astra, gpt-6.2-sol, gpt-6-luna). The catalog still has no `gpt-6.3-sol` / `gpt-6.3-luna` / `gpt-7*`, and no `claude-opus-5-6+` / `claude-fable-5-3+` / `claude-sonnet-5-6+`. The Anthropic newsroom has no new model. Its Dec 18 post, "Expanding our safeguards on AI research", mentions safeguards for the **next Opus model**, which suggests a new Opus is coming. The latest released models are still Fable 5.2 / Mythos 5.2 (Nov 9) (https://www.anthropic.com/news). I found no new OpenAI coding model. GPT-Live-1.2 (Dec 18) is a realtime/voice model, not a coding model.

**Part 2** (report only):
- **Mistral 5 Flash / Nano** (Dec 17, open-weight preview). Artificial Analysis now ranks it the top open-weights model from outside China. It scores Terminal-Bench **4.1** 44.4% (max) and Terminal-Bench-Science 0.1 22.9% (https://artificialanalysis.ai/models/mistral-5-0-flash, https://artificialanalysis.ai/articles/mistral-5-flash-and-nano). It has no SWE-bench score. It is well below the current roles, so it is not a candidate.
- BenchLM lists these releases for Dec 16–18, none with coding or agent scores: Gemini Helium (Google), INTELLECT-4 (Prime Intellect), GPT-Live-1.2 (OpenAI), Muse Glimmer 1.5 30B (Meta), and Mistral 5 Flash/Nano (https://benchlm.ai/model-updates/releases/december-2026). I could not find any independent SWE-bench or Terminal-Bench scores for INTELLECT-4.
- Snorkel Terminal-Bench **4.1** is unchanged and has no Dec 17–19 entries. Top scores: Copilot Fusion 71.2%; GPT-6.3 Astra 68.2%; Opus 5.5 65.8%; Fable 5.2 65.8%; Gemini 4 Carbon 64.5%; Sonnet 5.5 63.9% (https://snorkel.ai/leaderboard/terminal-bench/).
- Vals.ai Terminal-Bench **4.1** (Mini-SWE-agent harness) is unchanged since its Dec 17 update. Top scores: GPT-6.3 Astra 71.72%; Fable 5.2 66.16%; GPT-6.2 Astra 65.66%; Gemini 4 Carbon / Kimi K3.1 Pro 64.14% (https://www.vals.ai/benchmarks/terminal-bench-4-1).
- I found no new DeepSWE 1.1 or SWE-bench Pro re-scores.
- No cross-family candidate is clearly stronger than the current modelRoles.

## 2026-12-20
**Part 1**: no change. pi-catalog 19.8.6 (published Dec 20 03:54 UTC). It adds no same-family anthropic or openai-codex ids. Every role is already on the newest model in its family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.3-astra, gpt-6.2-sol, gpt-6-luna). The catalog still has no `gpt-6.3-sol` / `gpt-6.3-luna` / `gpt-7*`, and no `claude-opus-5-6+` / `claude-fable-5-3+` / `claude-sonnet-5-6+`. The Anthropic newsroom has no new model. Its Dec 20 item is an untitled Science post. The Dec 18 safeguards post about the **next Opus model** is still the only signal of an upcoming release. The latest released models are still Fable 5.2 / Mythos 5.2 (Nov 9) (https://www.anthropic.com/news). I found no new OpenAI model after GPT-6.3 Astra (Dec 11) and GPT-Live-1.2 (Dec 18, voice).

**Part 2** (report only):
- BenchLM lists no releases for Dec 19–20. The last entries are the four Dec 18 releases (Gemini Helium, Muse Glimmer 1.5 30B, GPT-Live-1.2, INTELLECT-4), none with coding or agent scores (https://benchlm.ai/model-updates/releases/december-2026).
- Snorkel Terminal-Bench **4.1** is unchanged and has no Dec 15–20 entries. Top scores: Copilot Fusion 71.2%; GPT-6.3 Astra 68.2%; Opus 5.5 65.8%; Fable 5.2 65.8%; Gemini 4 Carbon 64.5%; Sonnet 5.5 63.9%; GPT-6.2 Astra 62.1% (https://snorkel.ai/leaderboard/terminal-bench/).
- Vals.ai Terminal-Bench **4.1** (Mini-SWE-agent harness) is unchanged since its Dec 17 update. Top scores: GPT-6.3 Astra 71.72%; Fable 5.2 66.16%; GPT-6.2 Astra 65.66%; Gemini 4 Carbon / Kimi K3.1 Pro 64.14% (https://www.vals.ai/benchmarks/terminal-bench-4-1).
- I found no new DeepSWE 1.1 or SWE-bench Pro re-scores.
- No cross-family candidate is clearly stronger than the current modelRoles.

## 2026-12-21
**Part 1**: no change. pi-catalog is still 19.8.6 (published Dec 20 03:54 UTC). There has been no new release since then, and it adds no same-family anthropic or openai-codex ids. Every role is already on the newest model in its family (fable-5-2, opus-5-5, sonnet-5-5, gpt-6.3-astra, gpt-6.2-sol, gpt-6-luna). The catalog still has no `gpt-6.3-sol` / `gpt-6.3-luna` / `gpt-7*`, and no `claude-opus-5-6+` / `claude-fable-5-3+` / `claude-sonnet-5-6+`. The Anthropic newsroom has no new item after Dec 18. The Dec 18 safeguards post about the **next Opus model** is still the only signal of an upcoming release. The latest released models are still Fable 5.2 / Mythos 5.2 (Nov 9) (https://www.anthropic.com/news). OpenAI released **GPT-Ada** on Dec 21 (see Part 2). It is a new family with no id in the catalog, so it does not apply to this part.

**Part 2** (report only):
- **OpenAI GPT-Ada (Dec 21)** is a frontier model available only through the **Voyager** early-access partner program for selected partners. It is not generally available. OpenAI says it will later come to Codex, the API and partner platforms. The vendor reports GDPx (chip design) 37.1 in persistent mode against Fable 5.2 (max) at 15.6, and a top score on PCB Gym. It has **no SWE-bench, Terminal-Bench or DeepSWE scores** (https://openai.com/index/voyager/, https://benchlm.ai/model-updates/releases/december-2026). It is not in omp, so it is not yet a candidate. If it reaches openai-codex, it could fit `plan`/`slow`, but that depends on coding benchmarks.
- Snorkel Terminal-Bench **4.1** has a new entry, **Gemini Helium** (Dec 18, Antigravity CLI, xhigh), at **60.6%**, rank 11. The top 10 is unchanged: Copilot Fusion 71.2%; GPT-6.3 Astra 68.2%; Opus 5.5 65.8%; Fable 5.2 65.8%; Gemini 4 Carbon 64.5%; Sonnet 5.5 63.9%; GPT-6.2 Astra 62.1%; GPT-6.2 Sol 61.5% (https://snorkel.ai/leaderboard/terminal-bench/). Gemini Helium is below every current role, so it is not a candidate.
- Vals.ai Terminal-Bench **4.1** (Mini-SWE-agent harness) was refreshed Dec 20, and its top 10 is unchanged: GPT-6.3 Astra 71.72%; Fable 5.2 66.16%; GPT-6.2 Astra 65.66%; Gemini 4 Carbon / Kimi K3.1 Pro 64.14%; Sonnet 5.5 63.64%; Opus 5.5 62.12% (https://www.vals.ai/benchmarks/terminal-bench-4-1).
- I found no new DeepSWE 1.1 or SWE-bench Pro re-scores.
- No cross-family candidate is clearly stronger than the current modelRoles.

## 2026-12-23
(There is no 2026-12-22 entry on `main`; this one covers everything since 2026-12-21.)

**Part 1**: changed. pi-catalog 19.8.12 (published Dec 23 16:44 UTC) has the new ids `claude-opus-5-6` and `claude-sonnet-5-6`, seeded in `anthropic.kdl` (1M context, 128k max output, $4/$20 and $2/$10 per M tokens, same prices as before). Anthropic released both on Dec 21 (https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6).
- `default`, `consult`: `claude-opus-5-5` → `claude-opus-5-6`
- `task`: `claude-sonnet-5-5` → `claude-sonnet-5-6`
- Unchanged, already the newest in their family: `slow`/`advisor` fable-5-2, `plan` gpt-6.3-astra, `smol` gpt-6.2-sol, `tiny` gpt-6-luna. The catalog has no `gpt-6.3-sol`, no luna newer than `gpt-6-luna`, no `gpt-7*`, no GPT-Ada and no `claude-fable-5-3+`.
- Behaviour notes from the launch post: thinking cannot be turned off on either model (requests that try return an error). Opus 5.6 redirects blocked LLM-pretraining-research requests to Opus 5.5. Sonnet 5.6 costs about 10% more at default effort in Claude Code.

**Part 2** (report only):
- **Claude Opus 5.6 / Sonnet 5.6** (Dec 21), Terminal-Bench **4.1**, three separate sources that should not be mixed:
  - Snorkel: Opus 5.6 70.3% (#2), Sonnet 5.6 69.4% (#3); Copilot Fusion 71.2%, GPT-6.3 Astra 68.2%, Opus 5.5 / Fable 5.2 65.8%, Sonnet 5.5 63.9% (https://snorkel.ai/leaderboard/terminal-bench/).
  - Vals.ai (Mini-SWE-agent, updated Dec 22): GPT-6.3 Astra 71.72%; Opus 5.6 67.17% (#2); Fable 5.2 66.16%; Sonnet 5.5 63.64%; Sonnet 5.6 62.63%; Opus 5.5 62.12% (https://www.vals.ai/benchmarks/terminal-bench-4-1).
  - Vendor: Opus 5.6 73.0%; Opus 5.5 69.2%; Sonnet 5.5 68.8%; Fable 5.2 68.0%; Sonnet 5.6 67.9%; GPT-6.3 Astra 67.3% (https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6).
  - Sonnet 5.6 is about 1 point below Sonnet 5.5 in the Vals.ai and vendor numbers, and 5.5 points above it on Snorkel.
- Other vendor-reported scores from the same post: FrontierCode **2.0** Main, Opus 5.6 57.6%, Sonnet 5.6 52.1%, Fable 5.2 50.2%, Opus 5.5 47.3%, GPT-6.3 Astra 44.1%, Sonnet 5.5 42.2%. AutomationBench **1.5**, Gemini 4 Neon 71.0%, Opus 5.6 63.0%, Sonnet 5.6 50.0%, Fable 5.2 / GPT-6.3 Astra 45.0%, Sonnet 5.5 35.0%, Opus 5.5 27.0%.
- **Kimi K3.2 Flash** (Moonshot, Dec 22), vendor-reported: Terminal-Bench **4.1** 60.6 (GPT-6.2 Sol 61.5, Opus 5.5 66.4 in the same table); OSWorld **v2.1** 82.1; SWE-Marathon **v1.2** 48.3 against GPT-6.2 Sol 69.2 (https://officechai.com/ai/kimi-k3-2-flash-benchmarks/). Reported price is $0.30/$1.20 per M tokens. Not stronger than the current roles on coding.
- BenchLM also lists **GPT-6.2 Cyber** (OpenAI, Dec 21), with no scores on that page (https://benchlm.ai/model-updates/releases/december-2026). GPT-Ada is still limited to Voyager partners.
- I found no DeepSWE 1.1 or SWE-bench Pro scores for Opus 5.6 or Sonnet 5.6. The Mercor DeepSWE leaderboard returned 403.
- **Suggestion (not applied)**: consider `slow`/`advisor` fable-5-2 → `anthropic/claude-opus-5-6`. Opus 5.6 is ahead of Fable 5.2 on all three Terminal-Bench 4.1 sources (by 1.0 to 5.0 points) and on FrontierCode 2.0 and AutomationBench 1.5. This crosses families, so it needs a manual decision.

## 2026-12-25
(There is no 2026-12-24 entry on `main`; this one covers everything since 2026-12-23.)

**Part 1**: no change. pi-catalog 19.8.14 (published Dec 24 05:05 UTC) adds no newer same-family anthropic or openai-codex ids. Every role is already on the newest model in its family (fable-5-2, opus-5-6, sonnet-5-6, gpt-6.3-astra, gpt-6.2-sol, gpt-6-luna). The catalog has no `gpt-6.3-sol`, no luna newer than `gpt-6-luna`, no `gpt-7*`, no GPT-Ada and no `claude-fable-5-3+`. I found no new Anthropic model after Dec 21 (https://www.anthropic.com/news; it shows an empty Dec 25 heading) and no new OpenAI model after GPT-Ada / GPT-6.2 Cyber on Dec 21 (https://openai.com/news/).
- Note: the `models.json["<provider>"]` lookup in ROUTINE.md no longer works, because the file now uses a compressed format. This does: `jq -r --arg p anthropic '.providers[]|select(.[0]==$p)|.[2][][0]' models.json`. ROUTINE.md was not edited.

**Part 2** (report only):
- **DeepSeek V4.1 Flash 1214**, DeepSWE **v1.1**: 80.0% (#1) on the Fireworks index, ahead of GPT-6.3 Astra 77.8%, Gemini 4 Carbon 76.4%, GPT-6.1 Sol 69.3% and Opus 5.5 68.4%. Same harness for every model, avg@3, page dated Dec 16; not logged here before. Opus 5.6, Sonnet 5.6 and Fable 5.2 are not on it (https://fireworks.ai/specialized-intelligence-index/benchmarks/code-generation/deepswe-v1-1). Fireworks sells hosting for open-weight models, so it is not a neutral source. The vendor's own Terminal-Bench 4.1 figure is only 61.1 (released Dec 14, logged earlier). Worth watching as a cheap option, but one benchmark is not enough to suggest a role.
- **Tencent Hy4.1 flash** (Dec 24) (https://benchlm.ai/model-updates/releases/december-2026). I found no official scores. A search summary of one community PR gives 10/15 on DeepSWE-mini and 9/14 on terminal-bench-mini; these are small subsets, not comparable with the full benchmarks, and I did not open the PR (https://github.com/Kagandi/microharness/pull/189). Not a candidate.
- BenchLM also lists **Drex Max v2.5** (Nace.AI, Dec 24), a decision model line, with no coding scores on that page.
- Snorkel Terminal-Bench **4.1** has no entries after Dec 21. Top scores: Copilot Fusion 71.2%; Opus 5.6 70.3%; Sonnet 5.6 69.4%; GPT-6.3 Astra 68.2%; Opus 5.5 / Fable 5.2 65.8% (https://snorkel.ai/leaderboard/terminal-bench/).
- Vals.ai Terminal-Bench **4.1** is unchanged since Dec 22. Top scores: GPT-6.3 Astra 71.72%; Opus 5.6 67.17%; Fable 5.2 66.16% (https://www.vals.ai/benchmarks/terminal-bench-4-1).
- Opus 5.6 and Sonnet 5.6 are still missing from the SWE-bench Pro list on BenchLM (all lab-reported; Fable 5.2 93%, Opus 5.5 89.9%, Sonnet 5.5 81.3%) (https://benchlm.ai/benchmarks/swe-bench-pro) and from DeepSWE 1.1 on llm-stats (https://llm-stats.com/benchmarks/deepswe-1.1).
- The 2026-12-23 suggestion still stands and is not applied: consider `slow`/`advisor` fable-5-2 → `anthropic/claude-opus-5-6`. It crosses families, so it needs a manual decision. No new candidate today.

## 2026-12-26
**Part 1**: no change. pi-catalog is still 19.8.14 (published Dec 24 05:05 UTC), with no release since the last entry. Every role is already on the newest model in its family (fable-5-2, opus-5-6, sonnet-5-6, gpt-6.3-astra, gpt-6.2-sol, gpt-6-luna). The catalog has no `gpt-6.3-sol`, no luna newer than `gpt-6-luna`, no `gpt-7*`, no GPT-Ada and no `claude-fable-5-3+`. I found no new Anthropic model after Dec 21 (https://www.anthropic.com/news; it shows an empty Dec 26 heading) and no new OpenAI model after Dec 21 (https://openai.com/news/).

**Part 2** (report only):
- **InclusionAI Ling 3.3 Flash** (Dec 25, MIT, 560B total / 25B active, 1M context) is the only new release on BenchLM since the last entry (https://benchlm.ai/model-updates/releases/december-2026, https://huggingface.co/inclusionAI/Ling-3.3-flash). Vendor-reported, as listed by DeepInfra: Terminal-Bench **4.1** 61.1; DeepSWE **v1.1** 74.3; BrowseComp 93.0 (version not stated). DeepInfra price is $0.30/$0.90 per M tokens (https://deepinfra.com/inclusionAI/Ling-3.3-flash). There are no comparison scores for the current roles on that page, and the id is not in pi-catalog 19.8.14. Not a candidate.
- **Tencent Hy4.1 flash** (Dec 24): I still found no official coding scores.
- Snorkel Terminal-Bench **4.1** has no entries after Dec 21. Top scores: Copilot Fusion 71.2%; Opus 5.6 70.3%; Sonnet 5.6 69.4%; GPT-6.3 Astra 68.2%; Opus 5.5 / Fable 5.2 65.8% (https://snorkel.ai/leaderboard/terminal-bench/).
- Vals.ai Terminal-Bench **4.1** is unchanged since Dec 22. Top scores: GPT-6.3 Astra 71.72%; Opus 5.6 67.17%; Fable 5.2 66.16% (https://www.vals.ai/benchmarks/terminal-bench-4-1).
- DeepSWE **1.1**: the llm-stats page is dated Dec 26. Its top entries are Muse Wonder Full 0.790, Muse Wonder 0.788 and Gemini 4 Argon 0.779, with Fable 5.2 at 0.743 and Opus 5.5 at 0.742. Opus 5.6 and Sonnet 5.6 are not among the 50 of 68 models I could see (https://llm-stats.com/benchmarks/deepswe-1.1). The Fireworks index is unchanged since Dec 16 and does not list them either (https://fireworks.ai/specialized-intelligence-index/benchmarks/code-generation/deepswe-v1-1).
- SWE-bench Pro on BenchLM (all lab-reported) has the same top three, still without Opus 5.6 or Sonnet 5.6: Fable 5.2 93%, Opus 5.5 89.9%, Sonnet 5.5 81.3% (https://benchlm.ai/benchmarks/swe-bench-pro).
- The 2026-12-23 suggestion still stands and is not applied: consider `slow`/`advisor` fable-5-2 → `anthropic/claude-opus-5-6`. It crosses families, so it needs a manual decision. No new candidate today.

## 2026-12-27
**Part 1**: no change. pi-catalog 19.8.15 (published Dec 27 16:28 UTC) adds no anthropic or openai-codex ids compared with 19.8.14. Every role is already on the newest model in its family (fable-5-2, opus-5-6, sonnet-5-6, gpt-6.3-astra, gpt-6.2-sol, gpt-6-luna). The catalog has no `gpt-6.3-sol`, no luna newer than `gpt-6-luna`, no `gpt-7*`, no GPT-Ada and no `claude-fable-5-3+`. I found no new Anthropic model after Dec 21 (https://www.anthropic.com/news) and no new OpenAI model after Dec 21 (https://openai.com/news/).

**Part 2** (report only):
- **SubQ Savant 1.5** (Subquadratic, Dec 21; missed by earlier entries). 4M context, $0.10/$0.50 per M tokens.
  - Artificial Analysis, Terminal-Bench **4.1**: 47.0% on the model page (https://artificialanalysis.ai/models/releases/subq-savant-1-5). A secondary report gives 49.0% for the separate Coding Agent Index run in Claude Code, plus 73.7% on SWE-Atlas-QnA-AA (ahead of Muse Wonder Full at 69%) (https://magica.com/news/subquadratic-subq-savant-1-5-coding-agents).
  - Coding Agent Index, vendor's comparison as of Dec 20, relayed by the same report: Savant 1.5 51.3, Haiku 5.5 29.6, GPT-6 Luna 25.9; below GPT-6.3 Astra, Sonnet 5.5 and Opus 5.5. Each model uses its own best agent software, so harnesses differ.
  - Weak suggestion (not applied): possible `tiny` candidate in place of gpt-6-luna. It crosses vendors, the comparison is vendor-supplied, and the provider is not in `enabledProviders` (only `claude`). Catalog ids are listed under `opencode-zen`, among others.
- No model dated after Ling 3.3 Flash (Dec 25) on BenchLM (https://benchlm.ai/model-updates/releases/december-2026).
- **Tencent Hy4.1 flash** (Dec 24): the model card gives OSWorld **2.1** 74.9%, up 6.8 points from Hy4 flash (vendor-reported). It has no SWE-bench, Terminal-Bench or DeepSWE score (https://huggingface.co/tencent/Hy4.1-flash). Not a candidate.
- **GLM-5.4**: weights are on Hugging Face (754B, license tagged "other", no benchmark scores on the card) (https://huggingface.co/zai-org/GLM-5.4). Not a candidate.
- pi-catalog 19.8.15 adds gateway ids for Hy4.1 flash, Ling 3.3 Flash, Kimi K3.2 Flash and GLM-5.4. None is clearly stronger than the current roles.
- Snorkel Terminal-Bench **4.1** has no entries after Dec 21. Top scores: Copilot Fusion 71.2%; Opus 5.6 70.3%; Sonnet 5.6 69.4%; GPT-6.3 Astra 68.2%; Opus 5.5 / Fable 5.2 65.8% (https://snorkel.ai/leaderboard/terminal-bench/).
- Vals.ai Terminal-Bench **4.1** is unchanged since Dec 22. Top scores: GPT-6.3 Astra 71.72%; Opus 5.6 67.17%; Fable 5.2 66.16% (https://www.vals.ai/benchmarks/terminal-bench-4-1).
- DeepSWE **1.1**: same leaders on llm-stats (page dated Dec 27): Muse Wonder Full 0.790, Muse Wonder 0.788, Gemini 4 Argon 0.779; Fable 5.2 0.743, Opus 5.5 0.742 (https://llm-stats.com/benchmarks/deepswe-1.1). The Fireworks index is unchanged since Dec 16 (https://fireworks.ai/specialized-intelligence-index/benchmarks/code-generation/deepswe-v1-1). Neither lists Opus 5.6 or Sonnet 5.6.
- SWE-bench Pro on BenchLM (all self-reported) has the same top three, still without Opus 5.6 or Sonnet 5.6: Fable 5.2 93%, Opus 5.5 89.9%, Sonnet 5.5 81.3% (https://benchlm.ai/benchmarks/swe-bench-pro).
- The 2026-12-23 suggestion still stands and is not applied: consider `slow`/`advisor` fable-5-2 → `anthropic/claude-opus-5-6`. It crosses families, so it needs a manual decision.

## 2026-12-30
(There are no 2026-12-28 or 2026-12-29 entries on `main`; this one covers everything since 2026-12-27.)

**Part 1**: no change. pi-catalog 19.9.0 (published Dec 29 22:38 UTC; 19.8.16 came out earlier that day) adds no anthropic or openai-codex ids compared with 19.8.15. Every role is already on the newest model in its family (fable-5-2, opus-5-6, sonnet-5-6, gpt-6.3-astra, gpt-6.2-sol, gpt-6-luna). The catalog has no `gpt-6.3-sol`, no luna newer than `gpt-6-luna`, no `gpt-7*`, no GPT-Ada and no `claude-fable-5-3+`. I found no new Anthropic model after Dec 21 (https://www.anthropic.com/news; it shows a Dec 30 heading whose title did not render) and no new OpenAI model after Dec 21 (https://openai.com/news/).

**Part 2** (report only):
- **Sonnet 5.6 is now on the Fireworks DeepSWE v1.1 index** (page dated Dec 29): **76.3%**, rank 4, $5.33/task. Others: DeepSeek V4.1 Flash 1214 80.0% ($0.16), GPT-6.3 Astra 77.8% ($6.98), Gemini 4 Carbon 76.4%, Opus 5.5 68.4%, GPT-6 Luna 66.1% ($0.19). Opus 5.6 and Fable 5.2 are not in the top 25. Supports keeping `task` on sonnet-5-6 (https://fireworks.ai/specialized-intelligence-index/benchmarks/code-generation/deepswe-v1-1). Fireworks hosts open-weight models, so it is not a neutral source.
- **DeepSeek V4.1 Flash 1214** vs `tiny` (gpt-6-luna) on that same page: 80.0% vs 66.1% at a similar cost per task. Weak suggestion, not applied: worth trying for `tiny`. It crosses vendors, rests on one benchmark from one host, and no DeepSeek provider is in `enabledProviders`. I did not check which catalog id, if any, serves the 1214 snapshot.
- **Tencent Hy4.1 flash** has its first DeepSWE **v1.1** score on that page: 65.7%, rank 22, $0.06/task. Not a candidate.
- **StepFun Step 5** (about Dec 1; not logged here before) now has ids under `stepfun-cn`, `stepfun-plan` and `stepfun-plan-cn` in pi-catalog 19.9.0. Vendor-reported, via secondary coverage found in search: Terminal-Bench **4.1** 44.4%, DeepSWE 74.8% (version not stated) (https://tasp-alliance.org/ai-news/stepfun-step-5-api-cost-and-benchmarks). Not a candidate.
- No new general coding model found for Dec 26–30. BenchLM's last entry is Ling 3.3 Flash, Dec 25 (https://benchlm.ai/model-updates/releases/december-2026). The aibriefing tracker adds only robotics and video models (DM1-Flash, ETA-RL-27B, MAGI-2) and an access-gated cyber version of Gemini Helium (https://aibriefing.io/trackers/models/).
- Snorkel Terminal-Bench **4.1** has no entries after Dec 21. Top scores: Copilot Fusion 71.2%; Opus 5.6 70.3%; Sonnet 5.6 69.4%; GPT-6.3 Astra 68.2%; Opus 5.5 / Fable 5.2 65.8% (https://snorkel.ai/leaderboard/terminal-bench/).
- Vals.ai Terminal-Bench **4.1** is unchanged since Dec 22. Top scores: GPT-6.3 Astra 71.72%; Opus 5.6 67.17%; Fable 5.2 66.16% (https://www.vals.ai/benchmarks/terminal-bench-4-1).
- DeepSWE **1.1** on llm-stats (page dated Dec 30, 69 models, none verified): same leaders, Muse Wonder Full 0.790, Muse Wonder 0.788, Gemini 4 Argon 0.779; Fable 5.2 0.743, Opus 5.5 0.742. Opus 5.6 and Sonnet 5.6 are not listed (https://llm-stats.com/benchmarks/deepswe-1.1).
- SWE-bench Pro on BenchLM (page dated Dec 30, all self-reported) has the same top three, still without Opus 5.6 or Sonnet 5.6: Fable 5.2 93%, Opus 5.5 89.9%, Sonnet 5.5 81.3% (https://benchlm.ai/benchmarks/swe-bench-pro).
- The 2026-12-23 suggestion still stands and is not applied: consider `slow`/`advisor` fable-5-2 → `anthropic/claude-opus-5-6`. It crosses families, so it needs a manual decision.

## 2026-12-31
**Part 1**: no change. pi-catalog 19.9.1 (published Dec 30 21:57 UTC) adds no anthropic or openai-codex ids compared with 19.9.0; its Anthropic change is only the 2x Fast mode price multiplier. Every role is already on the newest model in its family (fable-5-2, opus-5-6, sonnet-5-6, gpt-6.3-astra, gpt-6.2-sol, gpt-6-luna). The catalog has no `gpt-6.3-sol`, no luna newer than `gpt-6-luna`, no `gpt-7*`, no GPT-Ada and no `claude-fable-5-3+`. I found no new Anthropic model after Dec 21 (https://www.anthropic.com/news; it shows a Dec 31 heading whose title did not render) and no new OpenAI model after Dec 21 (https://openai.com/news/).

**Part 2** (report only):
- **Agnes 3.1 Pro / 3.1 Flash** (Agnes AI, Dec 31, open weights; Flash is Apache 2.0). Agnes scores are the vendor's internal evaluations; competitor scores on the cards are copied from other sources, with different harnesses.
  - Pro (https://huggingface.co/Agnes-AI/Agnes-3.1-Pro): DeepSWE **1.1** 79.6 (card lists Opus 5.5 at 74.2); Terminal-Bench **4.1** 50.8, last of the six models on the card (GPT-6.3 Astra 66.2, Opus 5.5 66.4).
  - Flash (https://huggingface.co/Agnes-AI/Agnes-3.1-Flash): DeepSWE **1.1** 73.45 vs GPT-6 Luna 66.6; Terminal-Bench **4.1** 27.87 vs GPT-6 Luna 12.6; but τ³-Banking 28.9 vs GPT-6 Luna 40.2.
  - Neither id is in pi-catalog 19.9.1. Not candidates now; Flash is worth rechecking for `tiny` if it reaches the catalog and gets independent scores.
- **China Telecom Xing4.1-Flash** (Dec 30, Apache 2.0, about 285B total / 17B active, 1M context): BenchLM has no scores for it (https://benchlm.ai/models/xing4.1-flash). Not a candidate.
- Also new on BenchLM for Dec 30: Qwen-Audio-4 (Live/TTS/ASR) and LLaDA 3.0 Air Preview; I did not look for scores for these (https://benchlm.ai/model-updates/releases/december-2026).
- Fireworks DeepSWE **v1.1** (page dated Dec 30): same leaders. DeepSeek V4.1 Flash 1214 80.0% ($0.16/task), GPT-6.3 Astra 77.8% ($6.98), Gemini 4 Carbon 76.4% ($7.90), Sonnet 5.6 76.3% ($5.33); GPT-6 Luna 66.1% ($0.19). Opus 5.6 and Fable 5.2 are not among its 30 models (https://fireworks.ai/specialized-intelligence-index/benchmarks/code-generation/deepswe-v1-1).
- DeepSWE **1.1** on llm-stats (page dated Dec 31, 69 models): same leaders, Muse Wonder Full 0.790, Muse Wonder 0.788, Gemini 4 Argon 0.779; Fable 5.2 0.743. Opus 5.6 and Sonnet 5.6 are not listed (https://llm-stats.com/benchmarks/deepswe-1.1).
- Snorkel Terminal-Bench **4.1** has no entries after Dec 21. Top scores: Copilot Fusion 71.2%; Opus 5.6 70.3%; Sonnet 5.6 69.4%; GPT-6.3 Astra 68.2%; Opus 5.5 / Fable 5.2 65.8% (https://snorkel.ai/leaderboard/terminal-bench/).
- Vals.ai Terminal-Bench **4.1** is unchanged since Dec 22. Top scores: GPT-6.3 Astra 71.72%; Opus 5.6 67.17%; Fable 5.2 66.16% (https://www.vals.ai/benchmarks/terminal-bench-4-1).
- SWE-bench Pro on BenchLM (page dated Dec 31, all lab-reported) has the same top three, still without Opus 5.6 or Sonnet 5.6: Fable 5.2 93%, Opus 5.5 89.9%, Sonnet 5.5 81.3% (https://benchlm.ai/benchmarks/swe-bench-pro).
- Earlier suggestions still stand and are not applied: `slow`/`advisor` fable-5-2 → `anthropic/claude-opus-5-6` (2026-12-23, crosses families), and trying DeepSeek V4.1 Flash 1214 for `tiny` (2026-12-30, weak, crosses vendors). Both need a manual decision.
- Note for the next run: `models.json` is a packed format in 19.9.0 and 19.9.1, so ROUTINE.md's `models.json["anthropic"]` lookup fails. Ids are at `providers[i] = [providerId, _, [[modelId, ...], ...]]`.

## 2027-01-01
**Part 1**: no change. pi-catalog is still 19.9.1 (Dec 30 21:57 UTC), the same version as the previous run. Every role is already on the newest model in its family (fable-5-2, opus-5-6, sonnet-5-6, gpt-6.3-astra, gpt-6.2-sol, gpt-6-luna). I found no new Anthropic model after Dec 21 (https://www.anthropic.com/news; it shows a Jan 1 heading whose title did not render) and no new general OpenAI model after Dec 21 (https://openai.com/news/).

**Part 2** (report only):
- **Grok 5 Beta** (xAI, Dec 31). xAI-reported, max effort: Terminal-Bench **4.1** 67.7%, FrontierSWE **V2** 71.9%, SWE-Marathon **v1.2** 85.0%; AA AutomationBench 88.1% as recorded by BenchLM (https://benchlm.ai/models/grok-5-beta). I found no SWE-bench Pro or DeepSWE score, and it is not on the Snorkel or Vals boards. Secondary coverage gives AA Intelligence Index 60 (GPT-6.3 Astra 61, Opus 5.6 65), list price $2/$6 per million tokens, and an API limited to selected enterprise teams (https://dev.to/paullovelace/grok-5-beta-costs-1-dollar-per-million-input-tokens-in-beta-score-60-beats-grok-47-but-api-l4l). x.ai returned 403, so I did not read the launch post. Not in pi-catalog 19.9.1. Not a candidate now; recheck when the API opens and independent scores appear.
- **Kimi K3.1 Pro** is now on the Fireworks DeepSWE **v1.1** index (page dated Dec 31, 31 models): **78.9%**, rank 2, $1.68/task. Others: DeepSeek V4.1 Flash 1214 80.0% ($0.16), GPT-6.3 Astra 77.8%, Gemini 4 Carbon 76.4% ($7.90), Sonnet 5.6 76.3% (https://fireworks.ai/specialized-intelligence-index/benchmarks/code-generation/deepswe-v1-1). It is in pi-catalog under several providers (e.g. `moonshot/kimi-k3.1-pro`), but 64.14% on Vals Terminal-Bench 4.1 is below GPT-6.3 Astra and Opus 5.6, so it is not clearly stronger. Fireworks hosts open-weight models, so it is not a neutral source.
- **River-1-Base** (River AI, Dec 31) and Qwen-Image-3.5 (Dec 30) are also new on BenchLM's list; I found no benchmark scores for River-1-Base and did not look for any for the image model (https://benchlm.ai/model-updates/releases/december-2026). BenchLM has no January 2027 page yet.
- Vals.ai Terminal-Bench **4.1** (Mini-SWE-agent, updated Dec 31) has the same top three: GPT-6.3 Astra 71.72%; Opus 5.6 67.17%; Fable 5.2 66.16%. Sonnet 5.6 is #9 at 62.63%, just below Sonnet 5.5 at 63.64% (https://www.vals.ai/benchmarks/terminal-bench-4-1).
- Snorkel Terminal-Bench **4.1** has no entries after Dec 21. Top scores: Copilot Fusion 71.2%; Opus 5.6 70.3%; Sonnet 5.6 69.4%; GPT-6.3 Astra 68.2%; Opus 5.5 / Fable 5.2 65.8% (https://snorkel.ai/leaderboard/terminal-bench/).
- DeepSWE **1.1** on llm-stats (page dated Jan 1, 69 models): same leaders, Muse Wonder Full 0.790, Muse Wonder 0.788, Gemini 4 Argon 0.779; Fable 5.2 0.743. Opus 5.6, Sonnet 5.6 and Agnes 3.1 are not listed (https://llm-stats.com/benchmarks/deepswe-1.1).
- SWE-bench Pro on BenchLM (page dated Jan 1, all self-reported) has the same top three, still without Opus 5.6 or Sonnet 5.6: Fable 5.2 93%, Opus 5.5 89.9%, Sonnet 5.5 81.3% (https://benchlm.ai/benchmarks/swe-bench-pro).
- Earlier suggestions still stand and are not applied: `slow`/`advisor` fable-5-2 → `anthropic/claude-opus-5-6` (2026-12-23, crosses families), and trying DeepSeek V4.1 Flash 1214 for `tiny` (2026-12-30, weak, crosses vendors; catalog ids exist, e.g. `openrouter/deepseek/deepseek-v4.1-flash-1214`). Both need a manual decision.
