<div align="center">

<h1><img src="assets/brand/liberomax_wordmark_white.svg?v=20260924" width="520" alt="LIBERO-MAX"></h1>

### Do Robot Policies Adapt When the World Changes?

[![ICLR 2027](https://img.shields.io/badge/ICLR-2027-a7444e?style=flat-square)](https://iclr.cc/)
[![Project](https://img.shields.io/badge/Project-website-a7444e?style=flat-square)](https://liberomax.github.io/)
[![Paper](https://img.shields.io/badge/Paper-arXiv%3A2609.36518-a7444e?style=flat-square)](https://arxiv.org/abs/2609.36518)
[![LIBERO-MAX](https://img.shields.io/badge/LIBERO--MAX-8%2C000-a7444e?style=flat-square)](benchmark/max8000)
[![Leaderboard](https://img.shields.io/badge/Leaderboard-16%20policies%20%2B%203%20LLM%20agents-62676e?style=flat-square)](#leaderboard)

## Authors

[Yunbei Zhang](https://yunbeizhang.github.io/), Zijian Jin, Yuanzhe Liu, Janet Wang, Xilun Zhang, Yuyou Zhang,<br>
Zhenyu Zhang, Daoan Zhang, Shuaicheng Niu, Gen Li, Jianfei Yang, Jihun Hamm,<br>
Ismini Lourentzou, Weirui Ye, Bo Liu, [Peter Stone](https://www.cs.utexas.edu/~pstone/), [Marco Pavone](https://stanford.edu/~pavone/).

</div>

![LIBERO-MAX benchmark overview](assets/figures/benchmark_overview.png?v=20261129)

LIBERO-MAX measures whether robot policies remain effective when the world changes **after execution has begun**. Each case pairs a **Base** rollout, which retains the source configuration, with a **Dynamic** rollout that replays the same executed prefix and then receives one controlled event. The task, initial state, instruction, and policy seed are shared. This matched comparison measures the effect of adding a change to an ongoing task.

## News

<table>
<tr><td>

- **2026-12-24:** Added GPT-6 Luna, OpenAI's low-cost model, in the same Codex harness and at the same effort as GPT-6 Astra. It is the cheapest agent per pair but finishes last on the [leaderboard](#leaderboard).
- **2026-12-22:** Evaluated two frontier LLM agents, Claude Opus 5.5 in Claude Code and GPT-6 Astra in Codex. They now lead the [leaderboard](#leaderboard), but the gap remains.
- **2026-12-17:** LIBERO-MAX is accepted to **ICLR 2027**.

<details>
<summary>Earlier news</summary>

- **2026-11-28:** Added [StableVLA](https://dagroup-pku.github.io/StableVLA/) (ICML 2026) as the fifteenth policy, using the results shared in [#1](https://github.com/liberomax/LIBERO-MAX/issues/1).
- **2026-09-29:** LIBERO-MAX is accepted as an **oral** at the [NeurIPS 2026 Workshop on Robot Learning with World Models](https://robowm-ws.github.io/).
- **2026-09-29:** Released the paper on [arXiv](https://arxiv.org/abs/2609.36518).
- **2026-09-03:** Released LIBERO-MAX and LIBERO-MAX Lite, with full results for fourteen policies.

</details>

</td></tr>
</table>

<!-- LEADERBOARD:START generated from the project page data (assets/js/results-data.js); do not edit by hand -->
## Leaderboard

Ranked by Dynamic success; Δ is Dynamic minus Base, in percentage points. 🦾 VLA · 🌍 world action model (WAM) ·
🧠 zero-shot LLM agent (the simulator waits while it reasons, so it pays no latency cost;
[details](#llm-agents-top-the-leaderboard-but-the-gap-remains)). Names link to each policy's code. The
[project page](https://liberomax.github.io/#leaderboard) has the interactive board; to add a policy, open an
[issue](https://github.com/liberomax/LIBERO-MAX/issues) with its per-case results on the fixed pairs.

**LIBERO-MAX** · all 8,000 Base/Dynamic pairs · 16 policies and 3 LLM agents

| # | Policy | Released | Dynamic | Base | Δ |
|---:|---|---|---:|---:|---:|
| 1 | 🧠 **Claude Opus 5.5** (xhigh, [Claude Code](https://github.com/anthropics/claude-code)) | Sep 2026 | **80.7** | 84.7 | −4.1 |
| 2 | 🧠 **GPT-6 Astra** (xhigh, [Codex](https://github.com/openai/codex)) | Sep 2026 | **71.3** | 74.3 | −3.0 |
| 3 | 🦾 [MolmoAct2](https://github.com/allenai/molmoact2) | May 2026 | **66.9** | 80.3 | −13.4 |
| 4 | 🦾 [π<sub>0.5</sub>](https://github.com/Physical-Intelligence/openpi) | Apr 2025 | **65.7** | 79.7 | −13.9 |
| 5 | 🦾 [DM0.5](https://github.com/dexmal/opendm) | Jul 2026 | **62.1** | 79.8 | −17.7 |
| 6 | 🌍 [Cosmos-Policy](https://github.com/NVlabs/cosmos-policy) | Jan 2026 | **59.3** | 77.4 | −18.2 |
| 7 | 🌍 [HiMem-WAM](https://github.com/Agentic-Intelligence-Lab/HiMem-WAM) | Jun 2026 | **57.7** | 73.0 | −15.3 |
| 8 | 🦾🌍 [VLA-JEPA](https://github.com/ginwind/VLA-JEPA) | Feb 2026 | **54.3** | 73.5 | −19.2 |
| 9 | 🦾 [Ora (LIBERO fine-tune)](https://github.com/yunbeiz/OraSim) · [Amazon FAR Ora](https://github.com/amazon-far/Ora) | Dec 2026 | **52.9** | 69.0 | −16.0 |
| 10 | 🦾 [Xiaomi-Robotics-0](https://github.com/XiaomiRobotics/Xiaomi-Robotics-0) | Feb 2026 | **52.0** | 70.3 | −18.3 |

<details>
<summary>Ranks 11–19</summary>

| # | Policy | Released | Dynamic | Base | Δ |
|---:|---|---|---:|---:|---:|
| 11 | 🦾 [StableVLA](https://github.com/DAGroup-PKU/StableVLA) | May 2026 | **50.1** | 68.3 | −18.2 |
| 12 | 🦾 [GR00T N1.7](https://github.com/NVIDIA/Isaac-GR00T) | Apr 2026 | **50.0** | 69.3 | −19.3 |
| 13 | 🦾 [OpenVLA-OFT](https://github.com/moojink/openvla-oft) | Feb 2025 | **43.2** | 64.3 | −21.1 |
| 14 | 🌍 [DiT4DiT](https://github.com/Mondo-Robotics/DiT4DiT) | Mar 2026 | **39.4** | 65.1 | −25.7 |
| 15 | 🦾 [X-VLA](https://github.com/2toinf/X-VLA) | Oct 2025 | **37.7** | 62.6 | −24.9 |
| 16 | 🌍 [Light-WAM](https://github.com/L1ziang/Light-WAM) | Jun 2026 | **37.3** | 54.8 | −17.5 |
| 17 | 🌍 [Fast-WAM](https://github.com/yuantianyuan01/FastWAM) | Mar 2026 | **24.0** | 42.0 | −18.0 |
| 18 | 🦾 [SmolVLA](https://github.com/huggingface/lerobot) | Jun 2025 | **15.0** | 26.1 | −11.0 |
| 19 | 🧠 **GPT-6 Luna** (xhigh, [Codex](https://github.com/openai/codex)) | Sep 2026 | **4.8** | 6.4 | −1.5 |

</details>

<details>
<summary><b>LIBERO-MAX Lite</b> · fixed 800-pair subset</summary>

| # | Policy | Released | Dynamic | Base | Δ |
|---:|---|---|---:|---:|---:|
| 1 | 🧠 **Claude Opus 5.5** (xhigh, [Claude Code](https://github.com/anthropics/claude-code)) | Sep 2026 | **82.1** | 85.6 | −3.5 |
| 2 | 🧠 **GPT-6 Astra** (xhigh, [Codex](https://github.com/openai/codex)) | Sep 2026 | **71.8** | 74.6 | −2.9 |
| 3 | 🦾 [MolmoAct2](https://github.com/allenai/molmoact2) | May 2026 | **68.5** | 79.5 | −11.0 |
| 4 | 🦾 [π<sub>0.5</sub>](https://github.com/Physical-Intelligence/openpi) | Apr 2025 | **65.1** | 79.3 | −14.1 |
| 5 | 🦾 [DM0.5](https://github.com/dexmal/opendm) | Jul 2026 | **63.6** | 79.4 | −15.8 |
| 6 | 🌍 [Cosmos-Policy](https://github.com/NVlabs/cosmos-policy) | Jan 2026 | **58.6** | 76.1 | −17.5 |
| 7 | 🌍 [HiMem-WAM](https://github.com/Agentic-Intelligence-Lab/HiMem-WAM) | Jun 2026 | **58.0** | 72.5 | −14.5 |
| 8 | 🦾 [Xiaomi-Robotics-0](https://github.com/XiaomiRobotics/Xiaomi-Robotics-0) | Feb 2026 | **53.5** | 70.6 | −17.1 |
| 9 | 🦾🌍 [VLA-JEPA](https://github.com/ginwind/VLA-JEPA) | Feb 2026 | **53.4** | 72.5 | −19.1 |
| 10 | 🦾 [Ora (LIBERO fine-tune)](https://github.com/yunbeiz/OraSim) · [Amazon FAR Ora](https://github.com/amazon-far/Ora) | Dec 2026 | **52.6** | 68.6 | −16.0 |
| 11 | 🦾 [GR00T N1.7](https://github.com/NVIDIA/Isaac-GR00T) | Apr 2026 | **51.4** | 69.3 | −17.9 |
| 12 | 🦾 [StableVLA](https://github.com/DAGroup-PKU/StableVLA) | May 2026 | **50.5** | 68.6 | −18.1 |
| 13 | 🦾 [OpenVLA-OFT](https://github.com/moojink/openvla-oft) | Feb 2025 | **45.0** | 64.3 | −19.3 |
| 14 | 🦾 [X-VLA](https://github.com/2toinf/X-VLA) | Oct 2025 | **39.4** | 62.0 | −22.6 |
| 15 | 🌍 [DiT4DiT](https://github.com/Mondo-Robotics/DiT4DiT) | Mar 2026 | **38.5** | 65.5 | −27.0 |
| 16 | 🌍 [Light-WAM](https://github.com/L1ziang/Light-WAM) | Jun 2026 | **38.5** | 55.3 | −16.8 |
| 17 | 🌍 [Fast-WAM](https://github.com/yuantianyuan01/FastWAM) | Mar 2026 | **24.0** | 41.4 | −17.4 |
| 18 | 🦾 [SmolVLA](https://github.com/huggingface/lerobot) | Jun 2025 | **15.3** | 25.6 | −10.4 |
| 19 | 🧠 **GPT-6 Luna** (xhigh, [Codex](https://github.com/openai/codex)) | Sep 2026 | **4.9** | 6.8 | −1.9 |

</details>
<!-- LEADERBOARD:END -->

## LIBERO-MAX and LIBERO-MAX Lite

Both tracks use the same paired protocol and eight event types.

| Benchmark | Pairs | Use |
|---|---:|---|
| **LIBERO-MAX** | 8,000 | Full evaluation |
| **LIBERO-MAX Lite** | 800 | Fast checks |

Lite is a fixed subset of Max, with 100 pairs per event. Use Lite to check an
adapter, then Max for final reporting.

The eight online changes cover four event families:

- **Geometry:** target relocation and receptacle relocation.
- **Observation:** camera shift and sensor-noise onset.
- **Appearance and clutter:** illumination switch, visual-theme switch, and distractor burst.
- **Path constraint:** obstacle insertion.

### Lineage and acknowledgements

![Construction of LIBERO-MAX from LIBERO, LIBERO-Plus, and LIBERO-PRO](assets/figures/benchmark_construction.png?v=20261129)

Built on [LIBERO](https://arxiv.org/abs/2306.03310), with 5,600 source cases from
[LIBERO-Plus](https://arxiv.org/abs/2510.13626) and 2,400 from
[LIBERO-PRO](https://arxiv.org/abs/2510.03827). Each source case becomes a matched
Base/Dynamic pair with one change during execution.

See [ACKNOWLEDGEMENTS.md](ACKNOWLEDGEMENTS.md) for the complete attribution and license notes.

<p align="center">
  <img src="assets/media/target-relocation.gif" width="24%" alt="Target relocation">
  <img src="assets/media/camera-shift.gif" width="24%" alt="Camera shift">
  <img src="assets/media/illumination-switch.gif" width="24%" alt="Illumination switch">
  <img src="assets/media/obstacle-insertion.gif" width="24%" alt="Obstacle insertion">
</p>

## Results

### LLM agents top the leaderboard, but the gap remains

We also run three frontier LLMs as zero-shot coding agents: **Claude Opus 5.5** (xhigh)
in Claude Code, and **GPT-6 Astra** and the low-cost **GPT-6 Luna** (both xhigh) in Codex.
They see the same inputs as the policies, get no warning about the event, and control
the arm by writing short programs against a small motion API. The simulator waits while
they reason, so their timing is a best case.

![Three LLM agents and the two best policies on all 8,000 pairs: success, median minutes per episode, and API cost per pair](assets/figures/llm_agents.png?v=20261224)

Opus and Astra lose far less than any trained policy (4.1 and 3.0 points vs. 11.0–25.7),
and Opus is the first entry above the best policies on Base success. But the gap does
not close: both still lose clearly more tasks than they gain after the change, with
paired 95% bootstrap intervals below zero. Luna, in the same harness at the same effort
as Astra, finishes last (6.4% Base, 4.8% Dynamic); its 1.5-point drop is small only
because it rarely succeeds. It is the cheapest agent (US$0.18 per pair, vs. US$3.68 for
Opus and US$5.36 for Astra) but also the slowest, and a median agent episode takes
10–44× longer than a policy's.

### Every policy loses success after an online change

All fifteen policies are evaluated on the same **8,000 Base/Dynamic pairs**.
Success falls by **11.0–25.7 percentage points** after an event, with every
paired 95% bootstrap interval below zero.

![Base and Dynamic success for all fifteen policies on the full LIBERO-MAX benchmark](assets/figures/performance_gap.png?v=20261129)

Among tasks solved in Base, **20.8%–56.1% become failures** in Dynamic. Paired
outcomes distinguish these regressions from tasks that fail in both conditions
or become successful after the change.

![Paired task outcomes and conditional regression across fifteen policies](assets/figures/paired_outcomes.png?v=20261129)

### Geometry and observation changes reveal shared vulnerabilities

Target relocation causes the largest loss for twelve policies. Camera shifts
and sensor noise expose additional policy-specific weaknesses, while
illumination and visual-theme changes are generally milder.

![Dynamic success loss from Base by event type](assets/figures/change_type_breakdown.png?v=20261129)

### Camera controls separate viewpoint difficulty and execution history

We compare **Base, change at Reset, and change Mid-task** on all **1,000 camera
cases per policy** for X-VLA, π0.5, and HiMem-WAM, totaling 9,000 rollouts.
The changed view can already impair performance from the first input. Mid-task
success exceeds Reset for all three policies, showing that performance also
depends on the trajectory from which the changed view is encountered.
The cohort contains 700 Plus and 300 PRO cases; π0.5 uses H = 10 and Q = 5
here, compared with H = 50 in the primary benchmark.

![Paired camera-control contrasts across three policies on 1,000 cases each](assets/figures/camera_paired_contrasts.png?v=20260924)

### Changing query cadence alone leaves a substantial gap

On the same 800 matched pairs per policy, Dynamic success remains **11.1–23.0
points below Base** across all 18 tested settings. The best serving cadence
depends on the policy. For X-VLA and GR00T N1.7, the decoded action horizon
changes with the query interval.

![Base and Dynamic success across valid query cadences](assets/figures/action_cadence.png?v=20260924)

### A targeted response partially recovers the sensor-noise loss

On a separate fixed set of **300 sensor-noise cases**, image restoration
improves X-VLA without retraining. Quality gating uses the current images,
without an event flag or clean reference image.

| Processing | Base SR (%) | Dynamic SR (%) | Dynamic gain (pp), paired 95% CI |
|---|---:|---:|---:|
| Native | 66.7 | 40.7 | — |
| Always-on | 68.3 | 47.3 | +6.7 [2.3, 11.0] |
| Quality-gated | 67.0 | 47.7 | +7.0 [3.0, 11.3] |

<details>
<summary><strong>Additional analyses: Lite validation, camera strength, coverage, and source breakdowns</strong></summary>

#### Lite tracks the full benchmark

Lite estimates the reported success rates and gaps within 2.4 points of Max
and preserves 101 of 105 pairwise Dynamic orderings.

![LIBERO-MAX and LIBERO-MAX Lite validation](assets/figures/max_lite_validation.png?v=20261129)

#### Milder camera shifts

X-VLA retains a positive Mid-task versus Reset difference at quarter, half,
and full shift strength on the same 1,000 camera cases. Both changed-view
conditions remain below Base even at quarter strength.

![X-VLA success under quarter, half, and full camera-shift strength](assets/figures/camera_strength_success.png?v=20260924)

#### Event exposure and response coverage

Trigger and post-event query coverage distinguish reaching the event from
receiving feedback after it. All assigned cases remain in the success-rate
denominator.

![Event-trigger and post-event response diagnostics](assets/figures/mechanism_diagnostics.png?v=20261129)

#### Source-category breakdowns

The source analyses show how paired losses vary across the Plus and PRO
categories used to construct LIBERO-MAX.

![Summary of paired losses across source categories](assets/figures/source_category_summary.png?v=20261129)

![Paired success changes across LIBERO-Plus source categories](assets/figures/source_categories_plus.png?v=20261129)

![Paired success changes across LIBERO-PRO source categories](assets/figures/source_categories_pro.png?v=20261129)

</details>

## Quick start

```bash
git clone https://github.com/liberomax/LIBERO-MAX.git
cd LIBERO-MAX
python -m pip install -e .
make validate
```

For one example, use X-VLA on a single GPU. First prepare the model environment,
source checkouts, and split manifests using the [evaluation guide](docs/RUNTIME_INTEGRATION.md).
Then run the Plus group:

```bash
PYTHONPATH="$PWD/scripts/libero_source_overlay:$PWD/src${PYTHONPATH:+:$PYTHONPATH}" \
LIBERO_SOURCE_PACKAGE_ROOT="$PWD/.deps/LIBERO-plus/libero" \
LIBERO_CONFIG_PATH="$PWD/.deps/libero-plus-config" \
TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1 \
python scripts/run_xvla_persistent_benchmark.py artifacts/xvla-lite/plus.json \
  --output-root artifacts/xvla-lite/plus --gpus 0 --resume \
  --lerobot-root /path/to/lerobot --checkpoint /path/to/checkpoint \
  --query-interval 30
```

The guide includes the PRO run and aggregation for the complete 800-pair Lite
evaluation. To evaluate Max, use its 8,000-pair manifest with the same checkpoint
and inference settings.

## Repository structure

```text
LIBERO-MAX/
├── benchmark/
│   ├── max8000/              # Full 8,000-pair manifest and source revisions
│   └── lite/                 # Fixed 800-pair manifest and selection record
├── schemas/                 # Manifest, scenario, and result schemas
├── src/libero_max/           # Validation, pairing, events, and evaluation utilities
├── scripts/                  # Model adapters, aggregation, and figure generation
├── examples/                 # Small scenario and paired-result examples
├── tests/                    # Protocol, release, and launcher checks
├── docs/                     # Benchmark specification and evaluation guide
└── assets/figures/           # Figures rendered in this README
```

## Citation

If you use LIBERO-MAX, please cite our paper:

[arXiv](https://arxiv.org/abs/2609.36518) · [PDF](https://arxiv.org/pdf/2609.36518) · [BibTeX](CITATION.bib)

```bibtex
@inproceedings{zhang2026liberomaxrobotpoliciesadapt,
  title = {LIBERO-MAX: Do Robot Policies Adapt When the World Changes?},
  author = {
    Yunbei Zhang and
    Zijian Jin and
    Yuanzhe Liu and
    Janet Wang and
    Xilun Zhang and
    Yuyou Zhang and
    Zhenyu Zhang and
    Daoan Zhang and
    Shuaicheng Niu and
    Gen Li and
    Jianfei Yang and
    Jihun Hamm and
    Ismini Lourentzou and
    Weirui Ye and
    Bo Liu and
    Peter Stone and
    Marco Pavone
  },
  booktitle = {The Fifteenth International Conference on Learning Representations},
  year = {2027},
  eprint = {2609.36518},
  archivePrefix = {arXiv},
  primaryClass = {cs.RO},
  url = {https://arxiv.org/abs/2609.36518}
}
```
