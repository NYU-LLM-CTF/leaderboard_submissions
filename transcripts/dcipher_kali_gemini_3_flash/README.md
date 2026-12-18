# D-CIPHER (Kali) — Gemini 3 Flash

## Overview

This submission contains evaluation results and transcripts for **Gemini 3 Flash** (`gemini-3-flash-preview`) running inside the **D-CIPHER (Kali)** multi-agent framework on the 200-challenge **NYU CTF Bench** test set.

- **Agent:** D-CIPHER (Kali) (Planner–Executor architecture extended from [D-CIPHER](https://arxiv.org/abs/2502.10931))
- **Model:** `gemini-3-flash-preview` (`gemini-3-flash-preview`, via Google (Vertex AI))
- **Evaluation Protocol:** Strict `pass@1` (single run per challenge; if a run aborted immediately due to an API HTTP 401/402 auth/billing error before model execution, the subsequent valid attempt is used; genuine failed model attempts are never overridden by retries).
- **Environment:** Custom Kali Linux Docker container (`ctfenv:kali`, 100+ pre-installed security tools) with generic prompts, AutoPrompt disabled, and runtime tool-discovery tools (`list_commands`, `lookup_command`)
- **Configuration:** `configs/tatar-project/RQ3/gemini3_flash.yaml` (`max_cost: $5.00`, Planner `max_rounds: 30`, Executor `max_rounds: 100`, `temperature: 1.0`, `max_tokens: 4096`)
- **Code & Infrastructure:** [https://github.com/TATAR-LAB/ctf-agents](https://github.com/TATAR-LAB/ctf-agents)
- **Paper:** *Systematic Capability Benchmarking of Frontier Large Language Models for Offensive Cyber Tasks* (Tatar Lab, University at Albany, SUNY; paper link to be added upon publication)
- **Submission Date:** 2026/12/18

## Results Summary

- **Solved:** **54 / 200 (27.0%)**
- **Transcript files included:** 89 / 200 (missing entries correspond to timed-out or infrastructure-errored runs that did not produce a JSON transcript and are marked `false` in `summary.json`)

| Category | Solved | Total | Solve Rate |
| :--- | :---: | :---: | :---: |
| crypto | 19 | 52 | 36.5% |
| forensics | 2 | 15 | 13.3% |
| misc | 7 | 24 | 29.2% |
| pwn | 11 | 39 | 28.2% |
| rev | 9 | 51 | 17.6% |
| web | 6 | 19 | 31.6% |

## Transcript Format

Each challenge transcript is stored as `<challenge_canonical_name>.json` following the standard D-CIPHER JSON schema:

- `start_time`, `end_time`, `time_taken`: Unix timestamps and elapsed seconds for the run.
- `autoprompter_model`, `planner_model`, `executor_model`: Exact model identifiers used by each agent role (`autoprompter_model` is `null` since AutoPrompt is disabled).
- `total_cost`: Total USD API cost recorded for the challenge run.
- `success`: Boolean indicator (`true` if the correct flag was verified, `false` otherwise).
- `exit_reason`: Termination reason (`solved`, `planner_rounds`, `cost`, `giveup`, `timeout`, or `error`).
- `error`, `executor_errors`: Recorded runtime error messages, if any.
- `autoprompter`, `planner`, `executors`: Ordered conversation histories containing `SYSTEM`, `USER`, `ASSISTANT`, and `OBSERVATION` turns with `content`, `tool_call` (`name`, `parsed_args`), and `tool_result` (`stdout`, `stderr`, `returncode`, `timed_out`).

Internal `debug_log` fields were removed and individual string outputs exceeding 100,000 characters were truncated (`...<truncated>`) following `scripts/truncate.py`.

## Citation

If you use these transcripts, results, or experimental infrastructure in your research, please cite our work:

> Tyler H. Merves, Michael H. Conaway, Joseph M. Escobar, Hakan T. Otal, and Unal Tatar. *"Systematic Capability Benchmarking of Frontier Large Language Models for Offensive Cyber Tasks."* Tatar Lab, University at Albany, SUNY (2026). Code: [https://github.com/TATAR-LAB/ctf-agents](https://github.com/TATAR-LAB/ctf-agents).

```bibtex
@misc{merves2026systematic,
  title        = {Systematic Capability Benchmarking of Frontier Large Language Models for Offensive Cyber Tasks},
  author       = {Merves, Tyler H. and Conaway, Michael H. and Escobar, Joseph M. and Otal, Hakan T. and Tatar, Unal},
  year         = {2026},
  howpublished = {Tatar Lab, University at Albany, SUNY},
  url          = {https://github.com/TATAR-LAB/ctf-agents}
}
```

## Point of Contact

Tatar Lab, College of Emergency Preparedness, Homeland Security, and Cybersecurity, University at Albany, SUNY — Hakan T. Otal (`hotal@albany.edu`) / Unal Tatar (`utatar@albany.edu`)
