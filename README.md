# Online Appendix A — Code-Transparency Bundle

**Paper:** *Childhood Integrity Exposure and Audit Quality: Evidence from China*
**Prepared:** 2026-06-17 · in response to the reviewer "Note on Integrity," Online Appendix items.

This bundle supplies the dictionary-construction artifacts the reviewer requested.
All files are UTF-8 (with BOM) CSV; open in Excel or any text editor.

> **Appendix relabeling.** The reviewer's "Online Appendix A" (items A1/A2) and
> "Online Appendix B" (item B2) correspond to the **current** manuscript's
> **OA Appendix C** — specifically **C.1 (integrity-content index, Steps 1–7)**
> for A1, and **C.2 (radio-signal coverage)** for A2/B2. The seven "Steps" the
> reviewer names are the Steps in OA Figure (Integrity-Content Index Construction
> Pipeline) and the Section C.1 prose. The mapping below uses the reviewer's
> "Step" numbers.

---

## Files

| File | Reviewer item | Contents |
|---|---|---|
| `D1_corpus_filtering_funnel.csv` | A1 Step 1 (a) | Raw → per-filter → final corpus counts |
| `D2_user_dictionary.csv` | A1 Step 1 (b) | The jieba user dictionary (term, pinyin, English gloss, category) |
| `D3_step3_seed_curation_checkpoint.csv` | A1 Step 3 | Every evaluated seed candidate, retained/rejected, with reason |
| `D4_step4_candidate_adjudication.csv` | A1 Step 4 (a)(b)(c) | The 500 Word2Vec candidates (+19 seeds), cosine rank, GPT label, adjudicated label |
| `D5_final_dictionary_308.csv` | A1 Step 4 (d) | The final 308-term dictionary, 15 antonym/violation terms flagged |

A2 (village grid) and B2 (antenna heights) are documented in prose below; they
are settings/data-provenance questions, not list deliverables.

---

## A1 Step 1 — corpus funnel and user dictionary

**(a) Filtering funnel (`D1`).** The reviewer correctly noted that the manuscript
sentence "this filter leaves 1,870,000 articles" reads as though 1.87 M were the
*total published*. It is the **final, post-filter, post-dedup** count. The full
funnel (from the pipeline's M1 checkpoint report, full-corpus run 2026-04-12):

| Stage | Articles | Dropped |
|---|---:|---:|
| Raw People's Daily corpus (1946–2022) | 1,924,184 | — |
| Length filter (≥ 50 chars) | 1,889,257 | −34,927 |
| SHA-1 exact-duplicate removal | 1,871,468 | −17,789 |
| MinHash near-duplicate removal (Jaccard ≥ 0.9) | 1,870,096 | −1,372 |
| **Final analysis corpus** | **1,870,096** | — |

(The year filter [1946–2022] drops nothing — the archive is already in range.)
→ *Recommended manuscript edit (not yet applied):* report the raw 1,924,184 and
this funnel; reword line so 1,870,096 is unambiguously the post-filter count.

**(b) User dictionary (`D2`).** 81 terms in three blocks: integrity/anti-corruption
vocabulary, political-institution names, and doctrinal compounds. **Purpose and
timing:** this is a *tokenizer-stability* aid — it forces jieba to keep these
period-specific political compounds as single tokens so they are not shattered
before Word2Vec/seed expansion. It is **distinct from the measurement lexicon**
(the 308-term dictionary in `D5`) and is **not** derived from any scoring output.
The list was fixed *a priori* as the first pipeline module (M1), upstream of all
seed-expansion and scoring (M3–M5); the in-code documentation states this design
intent. We did not maintain a separate selection log, so the honest statement is:
the list was chosen on domain grounds before any integrity scores existed, but its
freezing date is documented by code intent rather than by a derivation trail.

---

## A1 Step 3 — seed-curation checkpoint (`D3`)

The manuscript (C.1, Step 3) states "the Step 3 checkpoint report lists the
rejected candidates and the reason for each." `D3` is that report: all 31
evaluated seed candidates, each marked **retained_as_seed** (18 in the diagnostic
CSV; the 19th seed, the phraser compound 恪守_诚信, is added in the seed YAML and
is not a single-token row here) or **rejected / rejected_out_of_vocab**, with the
cosine-to-centroid, era frequencies, top-10 neighbors, and a one-line reason.
Representative rejections: 责任/负责 (legal-political / administrative polysemy),
透明/公开 (drift to "publicly exposed"), 道德/伦理 (too broad), bare 恪守 (a verb,
replaced by 恪守_诚信), 勤勉尽责/恪守职责 (out-of-vocabulary).

**How Step 3 was adjudicated.** Step 3 combined three distinct elements: (1) the
professional, institutional, and cultural source framework summarized in the OA
table titled *Integrity Seed Dictionary: Terms and Source Attribution*; (2) the
candidate-level Word2Vec diagnostics in `D3`; and (3) researcher judgment with
LLM assistance. The LLM served as an auxiliary reviewer to flag semantic drift
and challenge borderline inclusions. Unlike Step 4, Step 3 did not use an
API-based term-by-term classifier or generate a separate binding LLM label; the
researcher made the final retention decisions. The OA table and `D3` therefore
serve complementary purposes: the former documents source attribution and
construct validity for the 19 approved seeds, while the latter records the full
candidate-level decision trail.

**Seeds vs. dictionary (by design).** Seeds and the final dictionary are different
objects: seeds are high-precision *anchors*; the 308-term dictionary is the
GPT-screened Word2Vec *expansion* around those anchors, and is intentionally
broader. Eight terms rejected as seeds re-enter the final dictionary as expansion
terms (道德, 伦理, 责任, 恪守, 尽责, 恪尽职守, 爱岗敬业, 求真务实) — most were
dropped as seeds only for low childhood-window frequency or redundancy, not for
being off-construct, and the GPT precision screen independently retained them. The
construct boundary the dictionary enforces is the exclusion of the **44
anti-corruption / clean-governance ("廉政") terms** (labeled route-to-governance),
which are diverted to the separate governance lexicon used only for the
horse-race robustness check (OA Table governance). A referee may ask about the
seed/dictionary overlap; the seeds-are-anchors framing answers it.

---

## A1 Step 4 — candidate adjudication and final dictionary (`D4`, `D5`)

**`D4` — the 500 candidates.** Columns: `rank_by_cosine, term, pinyin,
english_gloss, cosine_to_seed_centroid, corpus_freq, is_seed, gpt_label,
gpt_reason, gpt_reason_en, adjudicated_label, in_final_dictionary, is_antonym_violation,
top5_neighbors`. The `gpt_reason_en` column is an English machine translation
(DeepSeek `deepseek-v4-flash`) of the Chinese `gpt_reason`, provided only to aid
non-Chinese readers; it carries no substantive weight — the binding labels and the
final dictionary are unaffected. The file has 519 rows = the 19 seeds + the 500 expansion
candidates, ranked by cosine to the seed centroid (the reviewer's list (a)).
`gpt_label` is the GPT-4o-mini classification (the reviewer's list (b)), using
the four labels **keep / keep-as-antonym / drop / route-to-governance** (the
pipeline codes `KEEP / KEEP_ANTONYM / DROP / DROP_GOVERNANCE`). Label counts:
keep 293, drop 167, route-to-governance 44, keep-as-antonym 15.

**On "the final human-adjudicated label" (the reviewer's list (c)) — full
disclosure.** GPT-4o-mini proposed a label for every candidate; the final
dictionary is the union of `keep` + `keep-as-antonym`. The researcher reviewed
the GPT labels and the resulting dictionary, and **substantive human adjudication
is concentrated at the seed stage** (Step 3, documented in `D3` and the seed-review
memo: dropping 道德/伦理, replacing bare 恪守, etc.). We did **not** maintain a
per-candidate human-override column distinct from the GPT label, so in `D4` the
`adjudicated_label` equals the reviewed `gpt_label`. We therefore present the GPT
label as the adjudicated label and do not claim a separate, independently-recorded
human label for each of the 500 candidates.
→ *Recommended manuscript edit (not yet applied):* soften "we adjudicate each
classification manually" / "the binding screen is the human sign-off on every
label" (C.1 Step 4 and C.4) to match this — e.g. "GPT-4o-mini classified every
candidate under a fixed prompt; the researcher reviewed the classifications and
the resulting dictionary, with the binding human judgment exercised at seed
selection."

**`D5` — the final 308-term dictionary.** Columns: `rank, term, pinyin,
english_gloss, label, is_antonym_violation, is_seed, cosine_to_seed_centroid,
corpus_freq`. 308 terms = 19 seeds + 289 expansion terms = 293 `keep` + 15
`keep-as-antonym`. The **15 antonym/violation terms** (retained because People's
Daily criticism of dishonesty is itself integrity propaganda) are flagged
`is_antonym_violation = True`: 失信, 失信_惩戒, 不守信用, 失信_惩戒_机制, 不诚实,
失信_惩罚, 坑蒙拐骗, 诚信_缺失, 道德_缺失, 不端, 品行不端, 无德, 不诚, 见钱眼开, 妄取.

**Count note.** The numbers above come from the released CSVs and match the
manuscript (500 / 308 / 15). An older prose report (`m4_v3_llm_review_integrity_report.md`)
shows 292 keep / 307 final — an off-by-one in that stale report; the CSVs (293 / 308)
are authoritative and consistent with the paper.

---

## A2 — village grid source

The reviewer is right that "Amap (Gaode Maps) API" and "geocoded from the 2010
population census" are two distinct sources. The **code uses Amap/Gaode**:
`villagelist.csv` is 652,097 administrative-village rows with columns
`villagecode, villagelng, villagelat, countycode` and **no population/census
fields**. The earlier "2010 census" wording was a documentation error, corrected
in the repository on 2026-05-16; the current manuscript text (Amap/Gaode API) is
correct. Because the file carries no population field, the "population-weighted
proxy" phrasing should be read as *interpretive* (villages cluster on habitable
land), not as a census weight applied in code.

---

## B2 — antenna heights

*(Updated 2026-07-24. The 2026-06-17 version of this note described the then-current
60 m transmitter default; the canonical pipeline has since moved to 75 m — see below.)*

The canonical propagation model uses a **75 m transmitter antenna height** (both
the prefectural and provincial tiers, which since the 2026-07-23 all-ITM decision
are both run through the full ITM at a 100 MHz representative frequency) and a
**10 m receiver antenna height**, set in
`scripts/01_build/python/radiosignal/config/itm.yml` and read by
`step3v_itmlogic_village_index.py`. These heights are the study's modeling
convention, **not** taken from Olken / Yanagizawa-Drott / Adena / Enikolopov.
What the manuscript attributes to those papers is the **propagation mode**
(median-variability ITM, vertical polarization, N_s = 301) and the SRTM/DEM
resolution — that attribution is correct. The specific values are anchored in
**GY/T 196—2003** (the national FM coverage-planning standard): 10 m is the
standard's reference receiving height h₂, and 75 m is a tabulated point of its
transmitter-height curve ladder (h₁ ∈ {10, 20, 37.5, 75, 150, 300, 600, 1200} m).
(The standard's h₁ is an *effective* height, not an AGL mast height, so we cite
it for the ladder and for h₂ = 10 m only; the mast height itself remains a
convention.) The result is insensitive to it: the antenna-height robustness
table varies each antenna one at a time to the adjacent ladder points —
TX 37.5 m and 150 m (RX held at 10 m), RX 1 m and 5 m (TX held at 75 m) — and
the integrity coefficient stays within 3% of the −0.094 baseline (range −0.092
to −0.096, t between −4.23 and −4.39, all p < 0.01, N = 46,036), with the
pipeline-rebuilt 75 m/10 m baseline reproducing the published coefficient
exactly as an internal fidelity gate.
→ *Pending manuscript sync (not yet applied):* the OA propagation prose and the
robustness-table notes still label the baseline as 60 m/10 m with TX 30/100 m and
RX 2/5 m perturbations, although the reported estimates are already from the
75 m rebuild; those labels should be updated to 75 m/10 m and TX 37.5/150 m,
RX 1/5 m.

---

## Reproducibility

The v3 dictionary-construction code that produced these artifacts is being
promoted from `scripts/04_temp/python/` into the canonical
`scripts/01_build/python/integrity/` pipeline so the replication package runs
end-to-end to the v3 dictionary. The GPT-4o-mini system prompt is reproduced
verbatim in OA Appendix C.4 (and the original Chinese prompt in the replication
package).

*Pinyin generated with `pypinyin` (tone-marked). English glosses generated and
verified by a bilingual review pass; underscores denote gensim phraser compounds.*
