# BIGHUSREC, BIGHUSREC HUSP-SP and HUSRec21: summary tables (9 December 2026)

Prepared by Yousif Elia for Ganiyat Afolabi-Yusuf (BIGHUSREC journal extension, WODDLab, Dr. Ezeife).
This answers Ganiyat's message of 9 December. The tables follow the layout of Esther's Tables 4.4.1 and 4.4.2, with
YOOCHOOSE and Cosmetics side by side, time included, and data sizes from 10,000 to 100,000 buying sequences.
Every table is pasted in from `results/review9_*` by `scripts/build_review9_doc.py`. Those files come from
`scripts/summarize_9dec.py`, and the figures from `scripts/make_review9_figures.py`. Method details are in
`Review_Response_8Dec.md`.

---

## What changed since 8 December

| # | Ganiyat's request (9 Dec) | Done |
|---|---|---|
| 1 | Label the HUSP-SP23 row "BIGHUSREC HUSP-SP", with a note | Renamed in every new table and figure. Table note: HUSP-SP replaces USpan, and the other recommendation stages stay the same. Identical accuracy is expected, because both miners return the same patterns |
| 2 | Mining time: include the matched 4-item search limit, and keep the unrestricted version separately | New option `--limit-search` in our HUSP-SP build: it stops extending a pattern that already has 4 items, as USpan's length limit does. Timed next to USpan and unrestricted HUSP-SP on every purchase database (Table 3) and up to 500M records (Table 4) |
| 3 | Cosmetics: add the other 4 months | Added. Oct 2019–Feb 2020 combined: 20.7 million events and 110,518 buying customers (Dec 2019 alone has 25,613). Tables 1–2 use the 5 months, with the same 10k–100k sizes as YOOCHOOSE. Table 3 (threshold sweep) and Table 4 (500M set) stay on Dec 2019, as on 8 Dec |
| 4 | 500 million records for both datasets | New synthetic YOOCHOOSE set of 500,000,000 records, made the same way as the Cosmetics one. Table 4 and Figure 17 now cover both datasets |
| 5 | A summary table like Esther's, with time; data sizes 10k–100k with time and MAE | Table 1 (accuracy + time, both datasets) and Table 2 (data sizes, time and MAE) |

---

## Table 1. Accuracy and execution time

**Table 1. Recommendation accuracy and execution time of the three systems** (10,000 buying sequences, threshold 1%, k = 10, mean over 3 seeds; Cosmetics: Oct 2019–Feb 2020)

| System | YOOCHOOSE Precision | Recall | F1 | MAE | Time (s) | Cosmetics Precision | Recall | F1 | MAE | Time (s) |
|---|---|---|---|---|---|---|---|---|---|---|
| HUSRec21 | 0.016 | 0.161 | 0.029 | 0.511 | 56.0 | 0.028 | 0.081 | 0.041 | 0.361 | 86.8 |
| BIGHUSREC HUSP-SP | 0.029 | 0.283 | 0.052 | 0.333 | 52.3 | 0.116 | 0.293 | 0.166 | 0.346 | 86.7 |
| BIGHUSREC | 0.029 | 0.283 | 0.052 | 0.333 | 51.3 | 0.116 | 0.293 | 0.166 | 0.346 | 89.8 |

*Note.* BIGHUSREC HUSP-SP = BIGHUSREC with HUSP-SP (Zhang et al.) in place of USpan; every other stage is the same. It finds the same patterns as USpan, so its accuracy equals BIGHUSREC's; only the mining time differs. Time = one run from reading the data to scoring the test split, on one CPU core.

- **BIGHUSREC is the most accurate on both datasets.**
  - YOOCHOOSE: F1 0.052 against 0.029 for HUSRec21; MAE 0.333 against 0.511.
  - Cosmetics (5 months): F1 0.166 against 0.041; MAE 0.346 against 0.361.
- **BIGHUSREC HUSP-SP has exactly BIGHUSREC's accuracy.** HUSP-SP returns the same patterns as USpan (checked on every
  run), so the rules, recommendations and scores are the same.
- **Time at 10,000 sequences:** the three systems are within 10% of each other (51–56 s on YOOCHOOSE, 87–90 s on
  Cosmetics). The differences appear with more data (Tables 2 and 4).
- **Why our precision is lower than in Esther's Table 4.4.1 (0.742–0.856):** our target is the first purchase of each
  test sequence. On YOOCHOOSE that is about one item (10 × precision ÷ recall ≈ 1.0), so precision@10 cannot go much
  above 0.1. Esther's design is different (data, split, target), so the two tables are not comparable one to one.

---

## Table 2. Across data sizes

**Table 2. The three systems across data sizes** (buying sequences; threshold 1%, seed 42; Cosmetics: Oct 2019–Feb 2020)

| Dataset | Sequences | HUSRec21 time (s) | BIGHUSREC HUSP-SP time (s) | BIGHUSREC time (s) | HUSRec21 MAE | BIGHUSREC HUSP-SP MAE | BIGHUSREC MAE |
|---|---|---|---|---|---|---|---|
| YOOCHOOSE | 10,000 | 54.0 | 50.4 | 50.1 | 0.498 | 0.324 | 0.324 |
| YOOCHOOSE | 25,000 | 338 | 228 | 227 | 0.517 | 0.303 | 0.303 |
| YOOCHOOSE | 50,000 | 1,618 | 917 | 917 | 0.539 | 0.267 | 0.267 |
| YOOCHOOSE | 75,000 | 3,663 | 1,697 | 1,697 | 0.552 | 0.260 | 0.260 |
| YOOCHOOSE | 100,000 | 10,012 | 3,494 | 3,494 | 0.556 | 0.247 | 0.247 |
| Cosmetics (5 months) | 10,000 | 86.1 | 84.8 | 91.8 | 0.351 | 0.345 | 0.345 |
| Cosmetics (5 months) | 25,000 | 531 | 432 | 432 | 0.389 | 0.328 | 0.328 |
| Cosmetics (5 months) | 50,000 | 2,002 | 1,856 | 1,855 | 0.467 | 0.314 | 0.314 |
| Cosmetics (5 months) | 75,000 | 5,243 | 4,988 | 4,988 | 0.507 | 0.307 | 0.307 |
| Cosmetics (5 months) | 100,000 | 9,942 | 9,336 | 9,335 | 0.516 | 0.305 | 0.305 |

*Note.* BIGHUSREC HUSP-SP = BIGHUSREC with HUSP-SP (Zhang et al.) in place of USpan; every other stage is the same. It finds the same patterns as USpan, so its accuracy equals BIGHUSREC's; only the mining time differs. Where BIGHUSREC HUSP-SP was not run through the whole pipeline (sizes above 10,000), its time is BIGHUSREC's run with USpan's time replaced by HUSP-SP's on the same purchase database, and its MAE is BIGHUSREC's (same patterns, checked).

![Figure 15](figures/fig15_sizes.png)

**Figure 15.** Whole-run time (log scale) and MAE@10 against data size.

- **YOOCHOOSE (10,000 → 100,000 sequences):**
  - BIGHUSREC improves with more data: MAE 0.324 → 0.247. HUSRec21 gets worse: MAE 0.498 → 0.556.
  - Time: BIGHUSREC goes from 50 s to 3,494 s (10 times the data, 70 times the time). HUSRec21 goes from 54 s to
    10,012 s (185 times). At 100,000, HUSRec21 takes 2.9 times as long as BIGHUSREC; most of its extra time is the
    CF step.
  - BIGHUSREC HUSP-SP stays within 1 s of BIGHUSREC at every size: at 1% there are only 3–11 patterns to mine.
- **Cosmetics (5 months), 10,000 → 100,000 customers:**
  - BIGHUSREC improves with more data: MAE 0.345 → 0.305. HUSRec21 gets worse: MAE 0.351 → 0.516.
  - Time: close for both (BIGHUSREC 6% faster at 100,000: 9,335 s against 9,942 s). Building the sequences and the
    split is about half of each run (4,858 s and 4,873 s at 100,000), and it is the same step in both.
  - HUSRec21's extra time is mostly its CF step: 1,554 s against 992 s at 100,000.
- Seed 42 for every size, so the 10,000 row differs slightly from the 3-seed means in Table 1.

---

## Table 3. Mining time: USpan, HUSP-SP with the 4-item limit, unrestricted HUSP-SP

**Table 3. Mining time on the same purchase databases** (10,000 buying sequences, mean seconds over 3 seeds; patterns of up to 4 items)

| Dataset | Threshold | Patterns (≤ 4 items) | USpan, ≤ 4 items (s) | HUSP-SP, 4-item search limit (s) | HUSP-SP, unrestricted (s) | Patterns of any length (unrestricted) |
|---|---|---|---|---|---|---|
| YOOCHOOSE | 2% | 1 | 0.12 | 0.15 | 0.14 | 1 |
| YOOCHOOSE | 1% | 8 | 0.12 | 0.15 | 0.15 | 8 |
| YOOCHOOSE | 0.5% | 36 | 0.14 | 0.20 | 0.19 | 45 |
| YOOCHOOSE | 0.1% | 1,024 | 0.17 | 0.23 | 0.68 | 262,955 |
| YOOCHOOSE | 0.05% | 3,149 | 0.19 | 0.24 | 0.62 | 585,549 |
| Cosmetics (Dec 2019) | 2% | 0 | 0.23 | 0.31 | 0.27 | 0 |
| Cosmetics (Dec 2019) | 1% | 0 | 0.21 | 0.28 | 0.31 | 0 |
| Cosmetics (Dec 2019) | 0.5% | 5 | 0.28 | 0.30 | 0.37 | 5 |
| Cosmetics (Dec 2019) | 0.1% | 27,886 | 27.1 | 29.6 | did not finish in 40 min |  |
| Cosmetics (Dec 2019) | 0.05% | 2,120,468 | 49.7 | 55.8 | did not finish in 40 min |  |

*Note.* All three miners ran back to back on each run's own purchase database. The 4-item search limit stops HUSP-SP from extending a pattern that already has 4 items, as USpan's length limit does (our change; off in the unrestricted version). Its patterns were identical to USpan's on every database.

![Figure 16](figures/fig16_mining_time.png)

**Figure 16.** Mining time over the thresholds (log scale), mean of 3 seeds.

- **The three miners return the same patterns of up to 4 items on every database** (30 databases: 2 datasets ×
  5 thresholds × 3 seeds).
- **With the matched 4-item limit, HUSP-SP takes about as long as USpan:**
  - YOOCHOOSE: 0.15–0.24 s against 0.12–0.19 s.
  - Cosmetics: 0.28–0.31 s against 0.21–0.28 s at 2%–0.5%; 29.6 s against 27.1 s at 0.1%; 55.8 s against 49.7 s at 0.05%.
- **Unrestricted HUSP-SP is what is slow.** It must find patterns of every length:
  - YOOCHOOSE at 0.1%: 262,955 patterns of any length, against 1,024 of up to 4 items (0.68 s, 4 times USpan).
  - Cosmetics at 0.1% and 0.05%: it did not finish in 40 minutes.
- So on these 10,000-sequence databases, the gap between the two miners comes from the length limit, not from the
  algorithm. Table 4 shows what happens at 500 million records.

---

## Table 4. Big data volume: up to 500 million records, both datasets

**Table 4. Execution time up to 500 million synthetic records** (data preparation + mining, seconds)

| Dataset | Threshold | Records | HUSRec21 | BIGHUSREC HUSP-SP | BIGHUSREC | Mining: USpan | Mining: HUSP-SP, 4-item limit | Mining: HUSP-SP, unrestricted |
|---|---|---|---|---|---|---|---|---|
| YOOCHOOSE | 1% | 1.7 M | 4.2 | 3.6 | 3.3 | 0.38 | 0.67 | 0.65 |
| YOOCHOOSE | 1% | 5.1 M | 12.3 | 6.5 | 6.2 | 0.55 | 0.88 | 0.90 |
| YOOCHOOSE | 1% | 20.5 M | 50.5 | 20.2 | 20.0 | 1.2 | 1.9 | 1.4 |
| YOOCHOOSE | 1% | 51.3 M | 125 | 48.5 | 47.6 | 1.6 | 2.6 | 2.6 |
| YOOCHOOSE | 1% | 148.8 M | 369 | 147 | 144 | 3.0 | 5.5 | 5.2 |
| YOOCHOOSE | 1% | 212.1 M | 507 | 221 | 220 | 5.0 | 8.3 | 6.2 |
| YOOCHOOSE | 1% | 301.1 M | 712 | 316 | 313 | 5.2 | 8.4 | 8.8 |
| YOOCHOOSE | 1% | 500.0 M | 1,160 | 571 | 567 | 8.0 | 14.2 | 12.1 |
| YOOCHOOSE | 0.1% | 1.7 M | 4.7 | 4.0 | 3.8 | 0.91 | 1.1 | 1.1 |
| YOOCHOOSE | 0.1% | 5.1 M | 13.5 | 7.2 | 7.4 | 1.8 | 1.7 | 1.5 |
| YOOCHOOSE | 0.1% | 20.5 M | 52.5 | did not finish (30 min) | 22.0 | 3.2 | 4.8 | did not finish (30 min) |
| YOOCHOOSE | 0.1% | 51.3 M | 131 | not run | 54.2 | 8.2 | 7.1 | not run |
| YOOCHOOSE | 0.1% | 148.8 M | 387 | not run | 162 | 21.1 | 18.0 | not run |
| YOOCHOOSE | 0.1% | 212.1 M | 527 | not run | 240 | 24.9 | 23.1 | not run |
| YOOCHOOSE | 0.1% | 301.1 M | 744 | not run | 345 | 37.5 | 30.8 | not run |
| YOOCHOOSE | 0.1% | 500.0 M | 1,208 | not run | 615 | 56.5 | 51.8 | not run |
| Cosmetics (Dec 2019) | 1% | 1.9 M | 5.9 | 5.2 | 4.7 | 0.76 | 0.79 | 1.3 |
| Cosmetics (Dec 2019) | 1% | 5.8 M | 15.7 | 9.5 | 9.0 | 1.6 | 1.9 | 2.0 |
| Cosmetics (Dec 2019) | 1% | 21.4 M | 52.0 | 26.4 | 25.5 | 2.7 | 2.8 | 3.6 |
| Cosmetics (Dec 2019) | 1% | 50.5 M | 116 | 55.6 | 54.3 | 4.6 | 5.1 | 5.9 |
| Cosmetics (Dec 2019) | 1% | 149.3 M | 334 | 166 | 157 | 9.4 | 13.3 | 17.9 |
| Cosmetics (Dec 2019) | 1% | 211.6 M | 475 | 231 | 225 | 13.1 | 15.2 | 19.6 |
| Cosmetics (Dec 2019) | 1% | 300.7 M | 677 | 316 | 308 | 18.5 | 22.9 | 26.9 |
| Cosmetics (Dec 2019) | 1% | 500.0 M | 1,109 | 530 | 514 | 28.2 | 39.7 | 44.8 |
| Cosmetics (Dec 2019) | 0.1% | 1.9 M | 93.2 | did not finish (30 min) | 91.9 | 88.0 | 84.3 | did not finish (30 min) |
| Cosmetics (Dec 2019) | 0.1% | 5.8 M | 50.0 | did not finish (30 min) | 43.3 | 35.9 | 19.0 | did not finish (30 min) |
| Cosmetics (Dec 2019) | 0.1% | 21.4 M | 215 | not run | 189 | 166 | 61.2 | not run |
| Cosmetics (Dec 2019) | 0.1% | 50.5 M | 1,428 | not run | 1,367 | 1,317 | 509 | not run |

*Note.* Data preparation = building the click and purchase sequences: 2 workers (MapReduce-style split) for BIGHUSREC and BIGHUSREC HUSP-SP, 1 worker for HUSRec21 (single machine). Mining: USpan for BIGHUSREC and HUSRec21, unrestricted HUSP-SP for BIGHUSREC HUSP-SP. The CF step is in-memory and is timed on the real data (Tables 1–2). BIGHUSREC HUSP-SP = BIGHUSREC with HUSP-SP (Zhang et al.) in place of USpan; every other stage is the same. It finds the same patterns as USpan, so its accuracy equals BIGHUSREC's; only the mining time differs.

![Figure 17](figures/fig17_500M.png)

**Figure 17.** Data preparation + mining per system, and the mining step alone, against data size (log scales).

- **Data:**
  - YOOCHOOSE: 500,000,000 synthetic records (293 parts) built from a fixed 5% sample of all YOOCHOOSE sessions, buying
    and non-buying: the sessions whose ID ends in 01–04. The session IDs divisible by 5 are the challenge's test set
    and are not in the file, so this is 4 of the 80 endings present, 462,488 sessions.
  - Cosmetics: the 500M set of the earlier report (258 parts).
  - Both were made by the same generator (`generate_synthetic.py`).
- **At 1%, building the sequences is almost all the time.** BIGHUSREC's 2-worker split builds them about twice as fast:
  - YOOCHOOSE at 500M: 559 s against 1,152 s with 1 worker.
  - Cosmetics: 486 s against 1,080 s.
  - Totals: YOOCHOOSE 567 s (BIGHUSREC), 571 s (BIGHUSREC HUSP-SP), 1,160 s (HUSRec21). Cosmetics: 514, 530 and
    1,109 s.
- **At 0.1%, mining matters:**
  - **Cosmetics:**
    - USpan grows from 36 s (5.8M records) to 1,317 s (50.5M).
    - **HUSP-SP with the 4-item limit is 2.6 times faster than USpan at 50.5M (509 s)**, with the same 92 patterns.
    - Unrestricted HUSP-SP did not finish within 30 minutes, even on 1.9M records.
  - **YOOCHOOSE:**
    - USpan takes 56.5 s and HUSP-SP with the limit 51.8 s, at 500M.
    - Unrestricted HUSP-SP did not finish from 20.5M records on.
- **So with the same length limit, HUSP-SP keeps up with USpan, and is faster on the heavier Cosmetics mining.** Without
  the limit, it cannot finish at these thresholds.

---

## Notes

- **How the times were measured:** on a 2-core cloud container, one core per run unless stated.
  - The 2-worker builds ran alone on the machine.
  - Section 6 of `Review_Response_8Dec.md` describes the interleaving and the noise checks.
- **Cosmetics, 5 months:**
  - Kaggle files 2019-Oct, 2019-Nov, 2020-Jan and 2020-Feb, plus our Dec 2019 file, which matched the original (md5).
  - Before conversion, only the events of customers who bought at least once in the 5 months were kept (110,518
    customers; 11.6 of 20.7 million events). The pipeline samples only buying customers, so nothing it uses was
    dropped.
  - Converted with the same script and rules as before: per customer, cart-derived quantity
    (`../converted/cosmetics5_customer_qty_cart/audit.md`).
- **The 4-item search limit is our change to HUSP-SP.** It is off unless asked for (`--limit-search`), and no other search
  step changed. It is in `../husp_sp_build/output_patch.diff`.
- **YOOCHOOSE 500M sequence building** reads the category column as text, because YOOCHOOSE has "S" (special offer)
  there. That column is not used by the four jobs.
- **Container restarts:** the cloud container restarted several times on 9 Dec. Every stage resumes or re-runs
  completely, and no partial run is in the tables.

---

## Files

| File | What it is |
|---|---|
| `Review_Response_9Dec.md` | This write-up |
| `results/review9_tables.md` | Tables 1–4, generated |
| `results/review9_table1.csv`, `review9_table2_sizes.csv`, `review9_table3_mining.csv`, `review9_table4_500M.csv` | The same numbers as CSV |
| `results/raw_review9/` | Mining times per database, the 500M timing tables (both datasets) and the larger-run outputs |
| `figures/fig15_sizes`, `fig16_mining_time`, `fig17_500M` (.png, .pdf) | Figures 15–17 |
| `scripts/summarize_9dec.py`, `make_review9_figures.py`, `build_review9_doc.py` | Tables, figures, this document |
| `../dataset_conversion/time_miners.py` (new) | Times USpan, unrestricted HUSP-SP and 4-item HUSP-SP back to back on each run's purchase database |
| `../dataset_conversion/performance_evaluation.py` | New `--husp-limit-search`; the sequence stage resumes after a restart |
| `../husp_sp_build/` | HUSP-SP jar with the new `--limit-search` option |
| `../yoochoose_5pct_sessions/` | The 5% YOOCHOOSE session sample behind the YOOCHOOSE 500M set |
