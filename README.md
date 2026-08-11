# ARIS ⚔️🌙 — Auto Research In Sleep

<p align="center">
  <a href="https://huggingface.co/papers/2605.03042">
    <img src="docs/hf_daily_paper_1.svg" alt="Hugging Face Daily Paper · #1 Paper of the Day" width="360">
  </a>
</p>

[![Technical Report](https://img.shields.io/badge/Technical%20Report-arXiv%3A2605.03042-b31b1b?style=flat&logo=arxiv)](https://huggingface.co/papers/2605.03042)
[![ARIS Intro](https://img.shields.io/badge/ARIS%20Intro-HTML-1a4a8c?style=flat&logo=html5&logoColor=white)](https://wanshuiyin.github.io/Auto-claude-code-research-in-sleep/ARIS_INTRO.html)
[![AI Agents](https://img.shields.io/badge/AI%20Agents-AGENT__GUIDE.md-4B2E83?style=flat&logo=readthedocs&logoColor=white)](AGENT_GUIDE.md)
[![Featured on PaperWeekly](https://img.shields.io/badge/Featured%20on-PaperWeekly-red?style=flat)](https://mp.weixin.qq.com/s/tDniVryVGjDkkkWl-5sTkQ)
[![awesome-agent-skills](https://img.shields.io/badge/Featured%20in-awesome--agent--skills-blue?style=flat&logo=github)](https://github.com/VoltAgent/awesome-agent-skills)
[![GitHub stars](https://img.shields.io/github/stars/wanshuiyin/Auto-claude-code-research-in-sleep?style=flat&logo=github&logoColor=white&color=gold&label=Stars)](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/stargazers)
[![Cite](https://img.shields.io/badge/📖_Cite_Us-BibTeX-green?style=flat)](#citation)

[中文版 README](README_CN.md) · English &nbsp;|&nbsp; 🤖 **AI agents:** read [`AGENT_GUIDE.md`](AGENT_GUIDE.md) instead — structured for LLM consumption.

![ARIS Logo](docs/aris_logo.svg)

![Hero](docs/hero_combined.svg)

> 🌙 **Let Claude Code do research while you sleep.** Wake up to find your paper scored, weaknesses identified, experiments run, and narrative rewritten — autonomously.

ARIS is a set of **81 composable [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skills** covering the whole ML research lifecycle — literature survey → idea discovery → GPU experiments → autonomous review loops → paper writing → rebuttal → talks and posters. Its core mechanism is **cross-model adversarial review**: Claude Code executes, while an external model (GPT-5.6-Sol via [Codex MCP](https://github.com/openai/codex), by default) acts as a critical reviewer that probes for weaknesses the executor didn't anticipate.

🪶 **Radically lightweight — no infrastructure, zero lock-in.** Every skill is a plain-Markdown `SKILL.md`. No framework, no database, no Docker, no daemon. The same skills also run in [Codex CLI](skills/skills-codex/), [Cursor](docs/CURSOR_ADAPTATION.md), [Trae](docs/TRAE_ARIS_RUNBOOK_EN.md), [Antigravity](docs/ANTIGRAVITY_ADAPTATION.md), [Copilot CLI](docs/COPILOT_CLI_ADAPTATION.md), and [OpenClaw](docs/OPENCLAW_ADAPTATION.md) — see [Run ARIS elsewhere](#run-aris-elsewhere). No Claude or OpenAI API? See [Alternative model combinations](#alternative-model-combinations).

<details>
<summary><b>Why cross-model review instead of self-play?</b></summary>

Using one model for both execution and review tends to fall into local minima — the same model reviewing its own patterns creates blind spots. Cross-model review is adversarial: the reviewer actively probes weaknesses the executor didn't anticipate. Two models is deliberate: it's the minimum needed to break self-play blind spots, and the biggest gain is going from 1→2 reviewers, not 2→4. Claude Code brings fast, fluid execution; Codex (GPT-5.6-Sol, high reasoning effort) brings slower, more deliberate critique — **speed × rigor**.

</details>

> ⚠️ ARIS accelerates research, but it doesn't replace your judgment. Review generated ideas with your domain expertise, question assumptions, and make the final call yourself.

## Contents

- [Quick Start](#quick-start)
- [Workflows](#workflows)
- [Skills](#skills)
- [Setup](#setup)
- [Configuration](#configuration)
- [Run ARIS elsewhere](#run-aris-elsewhere)
- [Alternative model combinations](#alternative-model-combinations)
- [Results & community showcase](#results--community-showcase)
- [Ecosystem & related projects](#ecosystem--related-projects)
- [What's new](#whats-new)
- [Community & contributing](#community--contributing)
- [Citation](#citation) · [Acknowledgements](#acknowledgements) · [License](#license)

## Quick Start

```bash
# 1. Install the skills into your project (project-local symlinks, recommended)
git clone https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep.git
bash Auto-claude-code-research-in-sleep/tools/install_aris.sh ~/your-project
# Don't need all 81 skills? --list-groups / --groups X,Y / --skills X  (see Setup below)

# 2. Set up Codex MCP (powers the cross-model review skills)
npm install -g @openai/codex
codex login                                       # one-time ChatGPT auth
claude mcp add codex -s user -- codex mcp-server

# 3. Use in Claude Code
claude
```

```
> /idea-discovery "your research direction"     # W1 — be specific! not "NLP" but "factorized gap in discrete diffusion LMs"
> /experiment-bridge                            # W1.5 — have a plan? implement + deploy + collect results
> /auto-review-loop "your paper topic"          # W2 — review → fix → re-review overnight
> /paper-writing "NARRATIVE_REPORT.md"          # W3 — narrative → polished PDF (needs LaTeX)
> /rebuttal "paper/ + reviews" — venue: ICML    # W4 — parse reviews → draft safe rebuttal
> /research-pipeline "your research direction"  # Full pipeline: W1 → 1.5 → 2 → 3 end-to-end
> /research-wiki init                           # optional: persistent research memory (one-time)
```

Updating later:

```bash
cd Auto-claude-code-research-in-sleep && git pull
bash tools/smart_update.sh --apply   # updates safe skills, flags your personal customizations
```

📖 New to ARIS? Follow the step-by-step **[`SETUP_GUIDE.md`](SETUP_GUIDE.md)** ([中文](SETUP_GUIDE_CN.md)).

## Workflows

Each workflow runs independently or chains into the full pipeline:

```
/research-lit → /idea-creator → /novelty-check → /research-refine → /experiment-bridge → /auto-review-loop → /paper-writing → submit → /rebuttal
├────────────── W1: Idea Discovery ─────────────┤ ├─── W1.5 ────┤ ├───── W2 ─────┤ ├───── W3 ─────┤          ├── W4 ──┤
            📚 research-wiki — persistent memory (reads before ideation, writes after every stage)
```

| Workflow | One command | What it does |
|---|---|---|
| **W1 — Idea Discovery** | `/idea-discovery "direction"` | Survey → brainstorm 8–12 ideas → novelty check → GPU pilots → ranked report + refined proposal |
| **W1.5 — Experiment Bridge** | `/experiment-bridge` | Plan → implementation → cross-model code review → sanity check → GPU deploy → results |
| **W2 — Auto Review Loop** | `/auto-review-loop "topic"` | Reviewer scores the paper → Claude fixes / runs experiments → repeat until threshold (sleep through it) |
| **W3 — Paper Writing** | `/paper-writing "NARRATIVE_REPORT.md"` | Narrative → plan → figures → LaTeX → compiled PDF → improvement loop + audits |
| **W4 — Rebuttal** | `/rebuttal "paper/ + reviews" — venue: ICML` | Parse reviews → strategy → grounded draft under 3 safety gates → follow-up rounds |
| **W5 — Resubmit** | `/resubmit-pipeline "paper/" — venue: NeurIPS` | Text-only port to a new venue under hard guardrails ([details](docs/RESUBMIT_AND_TALK.md)) |
| **W6 — Conference Talk** | `/paper-talk "paper/" — venue: ICLR` | Paper → Beamer + PPTX + speaker notes → per-page polish → audits ([details](docs/RESUBMIT_AND_TALK.md)) |
| **Research Wiki** | `/research-wiki init` | Persistent memory: papers, ideas, experiments, claims — failed ideas become anti-repetition memory |
| **WM — Meta-Optimize** | `/meta-optimize` | ARIS analyzes its own usage logs and proposes reviewer-gated SKILL.md improvements |
| **Full pipeline** | `/research-pipeline "direction"` | W1 → W1.5 → W2 → W3 end-to-end |

### W1 — Idea Discovery & Method Refinement 🔍

Give a research direction; ARIS surveys the landscape, brainstorms 8–12 ideas via the reviewer model, filters by feasibility and novelty, pilots the top 2–3 on GPUs, then refines the winner into a problem-anchored proposal (`refine-logs/FINAL_PROPOSAL.md`) plus a claim-driven experiment plan. Dead ends are documented too.

**Targeted mode** — improve a specific paper with specific code:

```
/research-pipeline "improve method X" — ref paper: https://arxiv.org/abs/2406.04329, base repo: https://github.com/org/project
```

`ref paper` only = "what can be improved?" · `base repo` only = "what can I build with this code?" · both = "improve *this* paper using *this* code."

### W1.5 — Experiment Bridge 🔗

Turns an experiment plan into running code: implement (reusing existing code), cross-model code review before GPU time is spent, smallest-experiment sanity check, then full deployment via `/run-experiment` with monitoring and result collection. Sweeps with ≥10 jobs auto-route through `/experiment-queue` (OOM retry, crash-safe state).

### W2 — Auto Review Loop 🔁

The overnight loop: the reviewer identifies weaknesses → Claude rewrites sections, adds baselines, or runs new experiments → results feed back → repeat until score ≥ threshold (default 6/10) or `MAX_ROUNDS` (default 4). Experiments estimated >4 GPU-hours are skipped and flagged rather than launched. State persists to `REVIEW_STATE.json`, so the loop resumes automatically after context compaction. Reviewer difficulty is tunable: `medium` / `hard` (reviewer memory + debate) / `nightmare` (GPT reads your repo directly via `codex exec`).

### W3 — Paper Writing 📝

From a `NARRATIVE_REPORT.md` ([template](templates/NARRATIVE_REPORT_TEMPLATE.md)) to a compiled, page-limit-checked PDF: `/paper-plan` (claims-evidence matrix) → `/paper-figure` (data-driven plots/tables) → `/paper-write` → `/paper-compile` → `/auto-paper-improvement-loop` (2 review rounds + format check). Citations come from DBLP/CrossRef, not LLM memory. The PDF is tagged `submission-ready` **only** when the assurance gate passes three mandatory audits (`/proof-checker`, `/paper-claim-audit`, `/citation-audit`) — see [Configuration](#configuration). Requires LaTeX ([prerequisites](#setup)).

### W4 — Rebuttal 📝

Parses reviews into issue cards, builds a strategy under the venue's character limit, optionally runs supplementary experiments, then drafts and stress-tests the response. Three gates block finalization: **no fabrication** (every claim maps to paper/review/confirmed result), **no overpromise** (every promise user-approved), **full coverage** (every concern tracked). Outputs `PASTE_READY.txt` (exact char count) + `REBUTTAL_DRAFT_rich.md`.

### Research Wiki 📚 — persistent memory

Without it, every session starts from scratch. With it, `/research-lit` auto-ingests papers, `/idea-creator` reads failed ideas as a banlist before brainstorming, and `/result-to-claim` updates claim status. Four entity types (paper / idea / experiment / claim) with typed graph edges. Pure-Python stdlib, guarded by `if research-wiki/ exists` — no wiki, no impact. Inspired by [Karpathy's LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

### WM — Meta-Optimize 🧬

Claude Code hooks passively log skill invocations, failures, and parameter overrides to `.aris/meta/events.jsonl`. `/meta-optimize` mines the log for bad defaults and skill gaps, proposes minimal SKILL.md diffs, and applies them only after reviewer + user approval. One-time hook setup:

```bash
mkdir -p .claude .aris/meta tools/meta_opt
cp Auto-claude-code-research-in-sleep/templates/claude-hooks/meta_logging.json .claude/settings.json
cp Auto-claude-code-research-in-sleep/tools/meta_opt/*.sh tools/meta_opt/ && chmod +x tools/meta_opt/*.sh
```

## Skills

ARIS ships **81 skills** across literature, ideation, experiments, audit, writing, talks, patents, and meta-utilities. The full catalog (role / category / requirements per skill) lives in **[`docs/SKILLS_CATALOG.md`](docs/SKILLS_CATALOG.md)**.

| Use case | Start here |
|---|---|
| End-to-end research (idea → paper) | [`/research-pipeline`](skills/research-pipeline/SKILL.md) |
| Idea discovery + method refinement | [`/idea-discovery`](skills/idea-discovery/SKILL.md) |
| Run experiments from a plan | [`/experiment-bridge`](skills/experiment-bridge/SKILL.md) |
| Auto review → fix → re-review | [`/auto-review-loop`](skills/auto-review-loop/SKILL.md) |
| Narrative → polished PDF | [`/paper-writing`](skills/paper-writing/SKILL.md) |
| Reply to peer reviews | [`/rebuttal`](skills/rebuttal/SKILL.md) |
| Port a paper to a new venue | [`/resubmit-pipeline`](skills/resubmit-pipeline/SKILL.md) |
| Paper → conference talk | [`/paper-talk`](skills/paper-talk/SKILL.md) |
| Pre-submission integrity sweep | [`/integrity-forensics`](skills/integrity-forensics/SKILL.md) |
| Persistent research memory | [`/research-wiki`](skills/research-wiki/SKILL.md) |
| Patent drafting (CN / US / EP) | [`/patent-pipeline`](skills/patent-pipeline/SKILL.md) |

Community-contributed domain skills (EDA, robotics, communications, systems papers, …) are listed in the catalog. Add a `skills/your-skill/SKILL.md` and open a PR to contribute.

## Setup

📖 **The prescriptive walkthrough is [`SETUP_GUIDE.md`](SETUP_GUIDE.md)** ([中文](SETUP_GUIDE_CN.md)); this section is the quick reference.

### Prerequisites

1. [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
2. For review skills — [Codex CLI](https://github.com/openai/codex) registered as an MCP server:
   ```bash
   npm install -g @openai/codex
   codex login
   claude mcp add codex -s user -- codex mcp-server
   ```
3. For W3 paper writing only — LaTeX with `latexmk` and `pdfinfo`:
   ```bash
   # macOS:  brew install --cask mactex && brew install poppler
   # Ubuntu: sudo apt install texlive-full latexmk poppler-utils
   # Windows: MiKTeX or TeX Live + Poppler for Windows (add pdfinfo.exe to PATH)
   latexmk --version && pdfinfo -v   # verify
   ```

### Install

Project-local symlink install (recommended — each skill symlinks into `.claude/skills/<name>`, tracked by a manifest in `.aris/installed-skills.txt`):

```bash
git clone https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep.git ~/aris_repo
bash ~/aris_repo/tools/install_aris.sh ~/your-project
```

Selective install — pick groups or skills instead of all 81 (hard pipeline dependencies are auto-included; a bare TTY run opens a checkbox picker):

```bash
bash ~/aris_repo/tools/install_aris.sh --list-groups                   # show the 10-group catalog
bash ~/aris_repo/tools/install_aris.sh --groups paper-core,lit-search  # by group
bash ~/aris_repo/tools/install_aris.sh --skills paper-writing          # by skill
bash ~/aris_repo/tools/install_aris.sh --exclude patent-pipeline       # opt out (remembered)
```

<details>
<summary><b>Other installers & flags</b> — Windows, Codex mirror, Copilot CLI, global copy, migration, uninstall</summary>

```bash
# Windows (PowerShell, no WSL; flat per-skill junctions)
.\tools\install_aris.ps1 C:\path\to\your-project -Platform claude

# Codex CLI mirror (managed project install / reconcile)
bash tools/install_aris_codex.sh ~/your-codex-project
bash tools/install_aris_codex.sh ~/your-codex-project --reconcile

# GitHub Copilot CLI
bash tools/install_aris_copilot.sh ~/your-project

# Global copy install (one copy for every project; higher collision risk with other skill packs)
mkdir -p ~/.claude/skills && cp -r ~/aris_repo/skills/* ~/.claude/skills/

# Useful flags
bash ~/aris_repo/tools/install_aris.sh --dry-run      # show plan, no changes
bash ~/aris_repo/tools/install_aris.sh --uninstall    # remove only manifest-managed symlinks
bash ~/aris_repo/tools/install_aris.sh --from-old     # migrate pre-2026-04-20 nested installs
```

</details>

### Update

```bash
cd ~/aris_repo && git pull
bash tools/smart_update.sh          # dry-run: shows what would change
bash tools/smart_update.sh --apply  # updates safe skills; NEW upstream skills prompt one-by-one
                                    # (--add-new accepts all / --skip-new skips all)
```

Symlinked installs pick up content changes from `git pull` alone; rerun `install_aris.sh` to pick up *added or removed* skills. Smart update detects personal customizations (server paths, API keys) and flags them instead of overwriting.

### GPU & integrations (optional)

- **GPU auto-experiments** — declare your server in `CLAUDE.md`; three modes (local · remote SSH · [Vast.ai](https://vast.ai) on-demand) → [docs/GPU_SETUP.md](docs/GPU_SETUP.md). Serverless option via [Modal](skills/serverless-modal/SKILL.md). No GPU? Review/rewrite skills still work.
- **[Zotero](docs/integrations/ZOTERO.md)** · **[Obsidian](docs/integrations/OBSIDIAN.md)** · **[Feishu/Lark notifications](docs/integrations/FEISHU.md)** — each auto-skips silently if unconfigured.
- **Overnight runs** — allowlist the review tools in `.claude/settings.local.json` to skip permission prompts (`mcp__codex__codex`, `mcp__codex__codex-reply`, `Write`, `Edit`, `Skill(auto-review-loop)`).
- **[ARIS-Monitor](aris-monitor/)** — a tiny built-in always-on-top macOS widget that lights up when a session waits for approval: `cd aris-monitor && ./run.sh`.

## Configuration

Append `— key: value` to any command. Most-used parameters (full per-skill defaults → [docs/CUSTOMIZATION.md](docs/CUSTOMIZATION.md)):

| Parameter | Default | What it does |
|---|---|---|
| `effort` | `balanced` | Work intensity: `lite` (~0.4× tokens) / `balanced` / `max` (~2.5×) / `beast` (~5–8×). Reviewer reasoning never drops below its tier floor |
| `AUTO_PROCEED` | `true` | Auto-continue at checkpoints; `false` to approve each step |
| `human checkpoint` | `false` | Pause after each review round for your feedback |
| `sources` | `all` | Literature sources: `zotero`, `obsidian`, `local`, `web`, plus opt-in `semantic-scholar`, `deepxiv`, `exa`, `gemini`, `openalex` |
| `venue` | `ICLR` | Target venue (ICLR/NeurIPS/ICML/CVPR/ACL/AAAI/ACM/IEEE) — sets style file + page limit |
| `illustration` | `figurespec` | W3 method figures: `figurespec` (deterministic JSON→SVG) / `gemini` / `codex-image2` / `mermaid` / `false` |
| `gpu` | `local` | `local` / `remote` (SSH) / `vast` (auto-rent) |
| `reviewer` | `codex` | `codex` (GPT-5.6-Sol, default) / `oracle-pro` (GPT-5.5 Pro via [Oracle](https://github.com/steipete/oracle)) / `agy` (Gemini via Antigravity CLI) / `manual` (paste to any model) |
| `difficulty` | `medium` | Reviewer adversarialness: `medium` / `hard` / `nightmare` |
| `base repo` / `ref paper` | — | Build on an existing repo / improve an existing paper |

**Effort × assurance.** `effort` scales breadth (papers, ideas, pilot runs, review rounds); the orthogonal `assurance` axis decides whether audits are load-bearing. `max`/`beast` implies `assurance: submission`: paper-writing force-runs `/proof-checker` + `/paper-claim-audit` + `/citation-audit` in fresh threads and refuses the final report if `tools/verify_paper_audits.sh` fails. Specs: [`effort-contract.md`](skills/shared-references/effort-contract.md) · [`assurance-contract.md`](skills/shared-references/assurance-contract.md).

**Reviewer routing.** Skills pin the reviewer model per call (default `gpt-5.6-sol`; deep audits at `ultra` reasoning, everything else at `xhigh` — needs codex-cli ≥ 0.144.1). Alternatives and fallbacks: [`reviewer-routing.md`](skills/shared-references/reviewer-routing.md).

Skills are plain Markdown — fork and tune them: [docs/CUSTOMIZATION.md](docs/CUSTOMIZATION.md).

## Run ARIS elsewhere

| Platform | How |
|---|---|
| **Codex CLI** (native) | Full skill mirror in [`skills/skills-codex/`](skills/skills-codex/) + `install_aris_codex.sh`. Reviewer overlays: [Claude-review](docs/CODEX_CLAUDE_REVIEW_GUIDE.md) / [Gemini-review](docs/CODEX_GEMINI_REVIEW_GUIDE.md) |
| **Cursor** | [Adaptation guide](docs/CURSOR_ADAPTATION.md) |
| **Trae** (ByteDance) | [Runbook](docs/TRAE_ARIS_RUNBOOK_EN.md) |
| **Antigravity** (Google) | [Adaptation guide](docs/ANTIGRAVITY_ADAPTATION.md) |
| **GitHub Copilot CLI** | [Adaptation guide](docs/COPILOT_CLI_ADAPTATION.md) + `install_aris_copilot.sh` |
| **OpenClaw** | [Adaptation guide](docs/OPENCLAW_ADAPTATION.md) |
| **ARIS-Code CLI** (standalone) | Self-contained CLI with skills bundled — no Claude Code required. [English](docs/ARIS-Code-README_EN.md) · [中文](docs/ARIS-Code-README_CN.md) · [⬇️ Download](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/releases/latest); release notes on [Releases](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/releases) |

## Alternative model combinations

No Claude / OpenAI API? Swap in other providers — same cross-model architecture. ARIS ships **10 alternative routes** (Z.ai GLM, Alibaba Kimi/Qwen/MiniMax, free DeepSeek via [ModelScope](docs/MODELSCOPE_GUIDE.md), [OpenRouter](docs/OPENROUTER_GUIDE.md), Codex-as-executor with Claude/Gemini reviewers, Google Antigravity). Full routing table + per-route setup → **[docs/MODEL_COMBINATIONS.md](docs/MODEL_COMBINATIONS.md)**. Local MCP bridges live in [`mcp-servers/`](mcp-servers/).

## Results & community showcase

A real overnight 4-round W2 run climbed **5.0/10 (borderline reject) → 7.5/10 (review-ready)** while autonomously running 20+ GPU experiments; a real W3 improvement loop took an ICLR theory paper **4/10 → 8.5/10** across 3 rounds.

<details>
<summary><b>Round-by-round score progression</b> (real W2 overnight run)</summary>

| Round | Score | What happened |
|---|---|---|
| Initial | 5.0/10 | Borderline reject |
| Round 1 | 6.5/10 | Added standard metrics, discovered metric decoupling |
| Round 2 | 6.8/10 | Key claim failed to reproduce, pivoted narrative |
| Round 3 | 7.0/10 | Large seed study killed main improvement claim |
| Round 4 | **7.5/10** ✅ | Diagnostic evidence solidified, **review-ready** |

</details>

<details>
<summary><b>Community papers built with ARIS</b> — scores are AI-review signals, not venue acceptances</summary>

| Paper | AI-review signal | Status | Built by |
|---|---|---|---|
| CS conference submission | [CSPaper](https://cspaper.org/) 8/10 | Submitted, awaiting feedback | [@DefanXue](https://github.com/DefanXue) & [@Monglitay](https://github.com/Monglitay) |
| AAAI 2026 submission | [Stanford Agentic Reviewer](https://paperreview.ai/) 7/10 | Submitted (pure Codex CLI) | [@xinbo820-web](https://github.com/xinbo820-web) |
| [UAV-CC](community_papers/UAV-CC.pdf) | Under review | Submitted to IEEE TGRS | [@wxx827](https://github.com/wxx827) |

Since ARIS optimizes *through* AI-review loops, high AI scores are an expected byproduct, not proof of acceptance. **Used ARIS for a paper? Open an issue/PR to be featured.**

</details>

<details>
<summary><b>Reviewer screenshots</b></summary>

<img src="assets/community_showcase_8_10.png" width="700" alt="8/10 — CS Paper" />
<img src="assets/community_showcase_7_10_codex.png" width="700" alt="7/10 — AAAI 2026, Codex CLI" />

</details>

## Ecosystem & related projects

Sibling projects that grew out of ARIS, and community extensions:

| Project | What it is |
|---|---|
| [Anti-Autoresearch](https://github.com/wanshuiyin/Anti-Autoresearch) | Reviewer-side integrity forensics — 61 signals across 8 hack-pattern families; powers ARIS's `/integrity-forensics` pre-submission sweep |
| [ARIS-Anything](https://github.com/wanshuiyin/ARIS-Anything) | The ARIS loop generalized to non-academic research (due diligence, legal, market research, …) |
| [ARIS-Movie-Director](https://github.com/wanshuiyin/ARIS-Movie-Director) | The audited-loop methodology applied to multimodal storytelling and method figures |
| [ARIS-in-AI-Offer](https://github.com/wanshuiyin/ARIS-in-AI-Offer) | 23 bilingual ML/LLM interview cheat sheets, generated with `/render-html` |
| [Claude Fleet](https://github.com/tianyilt/claude-fleet) | Community dashboard for many parallel Claude Code / Codex windows (by [@tianyilt](https://github.com/tianyilt)) |

Community skills (15) and external extensions (rosetta, CitationClaw, posterly, paper-to-course, …) are indexed in [`docs/SKILLS_CATALOG.md`](docs/SKILLS_CATALOG.md). Thanks to every contributor!

## What's new

The dated changelog (new skills, breaking changes, migration notes) lives in **[CHANGELOG.md](CHANGELOG.md)**; ARIS-Code CLI release notes live on the **[Releases page](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/releases)**. Highlights:

- **2026-07-14** — Selective install: group/skill-level picks across all four installers ([#366](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/pull/366)); new [`/web-debug-search`](skills/web-debug-search/SKILL.md)
- **2026-07-12** — [`/integrity-forensics`](skills/integrity-forensics/SKILL.md): Anti-Autoresearch's hostile-reviewer sweep runs on your paper before submission ([#357](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/pull/357))
- **2026-07-10** — Reviewer default → GPT-5.6-Sol; deep audits at `ultra` reasoning ([#354](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/pull/354))

## Community & contributing

**Domain-specific skills welcome** — EDA, bioinformatics, robotics, HPC, or anything else. Add a `skills/your-skill/SKILL.md` and open a PR; see [`CONTRIBUTING.md`](CONTRIBUTING.md) ([中文](CONTRIBUTING_CN.md)) and [`dse-loop`](skills/dse-loop/SKILL.md) as an example.

Join the WeChat group for discussion on Claude Code + AI-driven research workflows:

<img src="docs/wechat_group.jpg" alt="WeChat Group QR Code" width="300">

## Citation

```bibtex
@article{yang2026aris,
  title={ARIS: Autonomous Research via Adversarial Multi-Agent Collaboration},
  author={Yang, Ruofeng and Li, Yongcan and Li, Shuai},
  journal={arXiv preprint arXiv:2605.03042},
  year={2026}
}
```

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=wanshuiyin/Auto-claude-code-research-in-sleep&type=Date&v=20260328)](https://star-history.com/#wanshuiyin/Auto-claude-code-research-in-sleep&Date)

## Acknowledgements

**Inspired by** [AI Scientist](https://github.com/SakanaAI/AI-Scientist) (Sakana) · [AutoResearch](https://github.com/karpathy/autoresearch) (Karpathy) · [FARS](https://analemma.ai/blog/introducing-fars/) (Analemma) · [PaperBanana](https://github.com/dwzhu-pku/PaperBanana) (PKU). **Core infra** — [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (execution) · [Codex CLI](https://github.com/openai/codex) (cross-model review via MCP). Full credits, integration acknowledgements, and platform-adaptation contributors: see the [contributor graph](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/graphs/contributors) and [`CHANGELOG.md`](CHANGELOG.md).

## License

[MIT](LICENSE)
