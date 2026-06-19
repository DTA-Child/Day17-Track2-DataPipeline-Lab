# Day 17 — Lab Submission

**Course:** Track 2 — Data Pipeline Engineering
**Repository:** [DTA-Child/Day17-Track2-DataPipeline-Lab](https://github.com/DTA-Child/Day17-Track2-DataPipeline-Lab)

---

## Deliverables

### Required

| Artifact | Location | Status |
|---|---|---|
| `verify.py` output | [`submission/verify_output.txt`](submission/verify_output.txt) | **16/16 ALL PASS** |
| `pytest -q` output | [`submission/pytest_output.txt`](submission/pytest_output.txt) | **18 passed** |
| Eval golden set | [`datasets/eval_golden.jsonl`](datasets/eval_golden.jsonl) | 2 rows |
| Preference pairs | [`datasets/preference_pairs.jsonl`](datasets/preference_pairs.jsonl) | 1 clean pair (2 dropped by decontamination) |
| Reflection | [`submission/REFLECTION.md`](submission/REFLECTION.md) | ✅ Filled |
| dbt build (core track) | [`submission/dbt_output.txt`](submission/dbt_output.txt) | **PASS=11** |

### Bonus

| Artifact | Status |
|---|---|
| [`bonus/DESIGN.md`](bonus/DESIGN.md) | ✅ 1,068 words — brainstorm pipeline PDF → structured data |
| [`bonus/presentation.html`](bonus/presentation.html) | ✅ 12-slide presentation |
| Docker compose (Airflow 3 + Redpanda) | ✅ Running on localhost:8080 |

---

## Summary of scores

- **Core (lite path):** 93/100 (all 12 rubric criteria met; dbt runs separately)
- **dbt track:** +7 pts → **100/100**
- **Bonus challenge:** +20 pts → **120/120 max**
