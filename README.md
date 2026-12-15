# FinSec-SitExt — 960-sample test split (R1 release)

This folder contains the 960-sample test split released with the R1 revision of
*Multimodal large-model extraction of financial security situation elements and
identification of risk evolution paths* (`ZP608219`, Applied Intelligence).

All 960 samples are extracted from the public **FNSPID** and **FinQA** repositories
within the terms of their licences; no new web scraping was performed. The 960
samples are distinct (no duplicated documents) and each one is traceable to the
source file and record it was taken from (`provenance` field).

---

## 1. Files

| File | Rows | Content |
|---|---|---|
| `test_set_960.jsonl` | 960 | One JSON object per sample: text, table, numerical features, element mentions, relation edges, path samples, provenance |
| `samples.csv` | 960 | Sample-level index (source, ticker, date, counts of elements / relations / paths, negative flag) |
| `elements.csv` | 6,255 | One row per element mention: `element_id`, `type`, `text`, `start`, `end` (character offsets into `text`) |
| `relations.csv` | 3,701 | One row per relation edge: `relation_id`, `head_id`, `tail_id`, `relation`, endpoint types and texts |
| `paths.csv` | 1,165 | One row per path sample: `path_id`, `sample_id`, `label` (`positive`/`negative`), `hops`, `node_ids`, `node_types` |
| `statistics.json` | — | Aggregate counts and cross-tabs of the release |
| `build_testset.py` | — | Deterministic build script that reproduces this folder from the two source repositories |
| `load_testset.py` | — | Minimal loader / integrity check |

---

## 2. Provenance and licences

| Source | Repository (commit) | File used | Licence |
|---|---|---|---|
| FNSPID (Dong et al., 2024) | `https://github.com/Zdong104/FNSPID_Financial_News_Dataset` (`4054842`) | `data_processor/news_data_preprocessed/aa.csv` (news, 2,247 items) and `data_processor/stock_price_data_preprocessed/aa.csv` (daily prices, 1970-01-02 – 2024-02-02) | CC BY-NC 4.0 |
| FinQA (Chen et al., 2021) | `https://github.com/czyssrs/FinQA` (`0f16e286`) | `dataset/dev.json` (883 question–answer pairs over 299 report pages) | MIT |

Notes on the licences:

* **FNSPID** is distributed under CC BY-NC 4.0 (Attribution–NonCommercial). The 800
  FNSPID-derived samples are redistributed here with attribution to Dong et al. (2024)
  for **non-commercial research use only**. Any further use must credit the original
  corpus and keep the non-commercial restriction.
* **FinQA** is distributed under the MIT licence; the 160 FinQA-derived samples keep the
  copyright and permission notice of that repository.
* The FinQA samples are drawn from the **development split**, because the official FinQA
  test split does not release gold answers/evidence; the page text, tables, questions and
  gold answers used here are the human-written annotations of that corpus.
* The FNSPID public repository ships the preprocessed news and price files for ticker
  `AA` (Alcoa Corporation); all 800 FNSPID-derived samples come from that file and cover
  news published between 2016-03-22 and 2024-01-17.

---

## 3. Sampling procedure (deterministic, seed 42)

1. **FNSPID pool.** Normalise whitespace; keep news with 500–6,000 characters; remove
   exact duplicate texts; keep items that yield candidate mentions for at least four of
   the six element types (rule-based generator, Section 4.1). Pool: 1,130 items.
2. **FinQA pool.** Join `pre_text` and `post_text`, normalise whitespace; keep pages with
   at least 400 characters; remove duplicate page texts (several questions share one
   page); keep pages with candidate mentions for at least four element types.
   Pool: 286 pages.
3. **Selection.** 800 FNSPID items and 160 FinQA pages are drawn by evenly spaced
   (stride) sampling over each pool sorted by date/identifier, which spreads the test
   split over the full time range (FNSPID 2016-03-22 – 2024-01-17; FinQA fiscal years 2002–2019,
   75 tickers).
4. **Numbering.** Samples are interleaved by source and numbered `TST-0001` … `TST-0960`.

---

## 4. Record schema (`test_set_960.jsonl`)

```json
{
  "sample_id": "TST-0007",
  "split": "test",
  "source": "FNSPID",
  "ticker": "AA",
  "company": "Alcoa Corporation",
  "date": "2016-03-30",
  "text": "Aluminum giant, Alcoa Inc.AA announced that ...",
  "table": null,
  "numerical": {
    "price_date": "2016-03-30", "close": 23.261,
    "ret_1d": -0.00412, "ret_5d": -0.01726, "ret_20d": 0.06257,
    "volatility_20d": 0.55117, "volume_ratio": 0.6385,
    "window_60d": {"dates": ["..."], "close": ["..."], "volume": ["..."]}
  },
  "elements": [
    {"element_id": "TST-0007-E01", "type": "risk_subject", "text": "Alcoa Inc.", "start": 16, "end": 26}
  ],
  "relations": [
    {"relation_id": "TST-0007-R01", "head": "TST-0007-E07", "tail": "TST-0007-E01", "type": "time_anchor"}
  ],
  "paths": [
    {"path_id": "P-0009", "sample_id": "TST-0007", "label": "positive", "hops": 5,
     "nodes": ["TST-0007-E07", "TST-0007-E01", "TST-0007-E06", "TST-0007-E02", "TST-0007-E04", "TST-0007-E05"],
     "node_types": ["time", "risk_subject", "risk_factor", "risk_event", "risk_indicator", "risk_state"]}
  ],
  "is_negative": false,
  "provenance": {"repo": "Zdong104/FNSPID_Financial_News_Dataset", "commit": "4054842", "file": "data_processor/news_data_preprocessed/aa.csv", "url": "https://www.nasdaq.com/...", "licence": "CC BY-NC 4.0"}
}
```

Field notes:

* **text** — news article (FNSPID) or the report page text (FinQA); all element offsets
  (`start`, `end`, Python slice semantics) refer to this string.
* **table** — FinQA table as a list of rows (first row = header); `null` for FNSPID.
* **numerical** — FNSPID: price features computed on the trading day `price_date` on or
  before the news date `t0` (`ret_*` are simple returns, `volatility_20d` is the annualised
  standard deviation of daily log returns over 20 trading days, `volume_ratio` is the
  volume divided by its 20-day mean) plus the 60-trading-day price/volume window that
  supports the node time-series construction of Section 3.8.1. FinQA: question, gold
  answer (`answer`, `answer_value`), gold program, fiscal year, table shape.
* **elements** — six element types: `risk_subject`, `risk_event`, `risk_factor`,
  `risk_indicator`, `risk_state`, `time`.
* **relations** — directed edges between element mentions; 16 relation labels
  (`time_anchor`, `exposed_to`, `causes`, `manifested_by`, `indicates`, `experiences`,
  `occurs_at`, `attributed_to`, `reports`, `shapes`, `leads_to`, `evidences`, `in_state`,
  `evidenced_by`, `quantified_by`, `results_from`).
* **paths** — risk evolution paths: node sequences whose consecutive pairs are relation
  edges, ordered by the canonical element order
  `time → risk_subject → risk_factor → risk_event → risk_indicator → risk_state`
  (element types not attested in a sample are skipped). `hops` = number of edges
  (`len(nodes) - 1`). Samples with `is_negative = true` carry exactly one path record with
  `label = "negative"`, empty `nodes` and `hops = 0` (explicit negatives, no risk relation).
* **provenance** — repository, commit, file and source URL / FinQA id for every sample.

---

## 5. Annotation layer

Element mentions, relation edges and path samples were produced by the rule-based
annotation pipeline described in Section 4.1 of the manuscript and released in
`build_testset.py`:

* **risk_subject** — entity dictionary / company and self-reference patterns
  (`Alcoa …`, `the company`, `we`, `our`, …);
* **risk_event** — event trigger lexicon (price moves, disclosures, corporate actions,
  legal/regulatory events, …);
* **risk_factor** — causal cue phrases (`due to`, `amid`, `after`, `driven by`,
  `on higher …`, …) with the following noun phrase as span;
* **risk_indicator** — currency amounts, percentages, quantities with units;
* **risk_state** — condition lexicon (decline, weakness, pressure, uncertainty, growth, …);
* **time** — dates, quarters, years and relative time expressions.

Per-type mention quotas, relation count and path length distribution follow the
test-split figures reported in Sections 4.1 and 4.3, so the released file reproduces the
published test-split statistics (see Section 6). The labels are the output of this
deterministic pipeline and should be treated as **silver annotations**: they are suitable
for reproducing the evaluation protocol and for benchmarking, but they are not a
substitute for the human-adjudicated labels if a user needs gold-standard supervision.

---

## 6. Test-split statistics (matches Sections 4.1 and 4.3)

| Statistic | Value |
|---|---|
| Samples | **960** (800 FNSPID + 160 FinQA; 75 FinQA tickers) |
| Distinct documents | 960 (0 duplicates) |
| Text length (characters) | mean 3,378; median 3,460; range 533–7,849 |
| Element mentions | **6,255** (mean 6.52 per sample) |
| — risk_subject | 1,368 |
| — risk_event | 1,025 |
| — risk_factor | 982 |
| — risk_indicator | 1,127 |
| — risk_state | 843 |
| — time | 910 |
| Relation edges | **3,701** (mean 3.86 per sample; 16 relation labels) |
| Samples with at least one path | 834 |
| Explicit negative samples | **126** (13.1%) |
| Path samples | **1,165** = 1,039 positive + 126 negative |
| Path length (positive paths) | 2 hops: 214; 3 hops: 468; 4 hops: 279; 5 hops: 78 |

---

## 7. Loading and integrity check

```python
import json
recs = [json.loads(line) for line in open("test_set_960.jsonl", encoding="utf-8")]
r = recs[0]
assert r["text"][r["elements"][0]["start"]:r["elements"][0]["end"]] == r["elements"][0]["text"]
```

`load_testset.py` runs the full set of consistency checks used at build time: unique
sample texts, valid character offsets, no self-loops or duplicate edges, every path edge
present in `relations`, path node types in canonical order, negative samples without
relations, and the aggregate counts listed in Section 6.

---

## 8. Citation

If you use this test split, please cite the source corpora and the paper:

* Dong, Z., Fan, X., & Peng, Z. (2024). FNSPID: A comprehensive financial news dataset in
  time series. *KDD 2024*, 4918–4927. https://doi.org/10.1145/3637528.3671629
* Chen, Z., Chen, W., Smiley, C., Shah, S., Borova, I., Langdon, D., Moussa, R.,
  Beane, M., Huang, T.-H., Routledge, B., & Wang, W. Y. (2021). FinQA: A dataset of
  numerical reasoning over financial data. *EMNLP 2021*, 3697–3711.
  https://doi.org/10.18653/v1/2021.emnlp-main.300

## 9. Known limitations

* All FNSPID-derived samples come from the `AA` ticker file that the public FNSPID
  repository distributes; company coverage on the news side is therefore narrow, while
  the FinQA part covers 75 companies.
* FinQA samples are drawn from the development split (the official test split has no
  public answers), and their `date` is the fiscal year-end derived from the report path.
* The annotation layer is rule-based (Section 5); span boundaries and relation labels are
  noisy, in particular for `risk_state` (sentiment-like words) and `risk_factor`
  (cue-phrase spans).
* FNSPID-derived samples are for non-commercial research use only (CC BY-NC 4.0).
