# The `knee` dataset of 2 July 2026: provenance

`knee_dataset` is the `knee` configuration of the clean technology phrase dataset. It was exported
on 2026-07-02. This document states only what a record of the
build contains or what a stated measurement on the exported files returns. Section 11 lists what
no surviving record contains. Section 10 answers three questions about the dataset.

## 1. Build order

| Step | What happens | Result |
|:--|:--|:--|
| 1 | seed extraction from ten reference sources | 3,452 seeds |
| 2 | seed audit and three-model review | 3,404 seeds |
| 3 | seed split | 2,989 train seeds, 415 evaluation seeds |
| 4 | candidate pool from the patent corpus | 22.7 million noun chunks |
| 5 | positive expansion with an AND gate | `seen_pos.json`, 10,049 phrases |
| 6 | hard negatives | `seen_hn.json` and `unseen_hn.json`, 95,527 phrases |
| 7 | held-out gold from the evaluation seeds | `eval_unseen_gold.csv`, 1,234 phrases |
| 8 | test reservation and grounding | 362,049 training and 11,252 test sentences |

The counts of steps 1 to 4 come from the seed extraction run, the cached seed review, the
pipeline figure of 2026-07-08 and the build audit of 2026-06-27 to 29. The counts of steps 5 to 8
come from the exported files.

## 2. Step 1: the seeds

The seed list was written on 2026-02-04 and has 3,452 rows. The executed extraction run records
every count in this section.

### 2.1 Sources

| # | Source | Part used | Entries | Chunks extracted |
|:--|:--|:--|--:|--:|
| 1 | CPC Y02 classification scheme | titles | 340 | 1,835 |
| 2 | WIPO IPC Green Inventory | descriptions | 188 | 695 |
| 3 | OECD ENV-TECH, "Measuring environmental innovation using patent data" (2015) | pages 21 to 23 | 91 | 326 |
| 4 | EU Taxonomy | objectives and activities | 260 | 1,211 |
| 5 | Nature Reviews Clean Technology | aims and scope | 32 | 83 |
| 6 | EU Net-Zero Industry Act technologies, World Bank report | page 66 | 62 | 259 |
| 7 | UNIDO Cleantech Framework | pages 10 to 11 | 47 | 234 |
| 8 | ISO 59004 circular economy principles (BSI) | pages 5 to 6 | 108 | 141 |
| 9 | IEA Clean Energy Technology Guide | technology names | 597 | 2,307 |
| 9 | IEA Clean Energy Technology Guide | technology descriptions | 597 | 13,019 |
| 10 | UN CTCN technology taxonomy | all entries | 506 | 1,587 |
| | **Total** | | **2,231** | **21,697** |

Each entry is one text, mostly a single line of the source.

### 2.2 Extraction

Each source entry is sent to `gpt-5.2` with `temperature = 0` and `reasoning_effort = "none"`.
A forced function call `extract_noun_chunks` returns a list of noun chunks of 1 to 5 words. The
system prompt reads:

```
You are a specialized NLP expert focused on cleantech, circular economy and environmental
terminology extraction. Your task is to identify ALL meaningful noun chunks from technical texts
in these domains.

EXTRACTION RULES:
1. Include single technical nouns (e.g., "biomass", "electrolysis", "turbine")
2. Include compound noun phrases up to 5 words (e.g., "solar photovoltaic panel system")
3. Capture domain-specific terminology (energy, environment, sustainability, climate)
4. Extract both generic and specific terms (e.g., "battery" AND "lithium ion battery")
5. Include process names (e.g., "anaerobic digestion", "carbon sequestration")
6. Capture technology categories (e.g., "renewable energy", "energy storage")

AVOID:
- Pure adjectives or verbs without nouns
- Articles, prepositions, conjunctions as standalone items
- Partial phrases that don't form complete concepts
```

The user prompt reads:

```
Extract ALL relevant noun chunks from this cleantech text. Be comprehensive and include both broad
categories and specific technical terms:

Text: "{text}"

Focus on identifying every noun and noun phrase that could be relevant to clean technology,
circular economy and environmental terminology.
```

### 2.3 Normalization

These rules apply in order.

1. The returned chunk must occur in its source text, case-insensitive, with or without punctuation.
   The returned string is kept as `original_chunk`.
2. Lowercase, replace every character outside `a-z0-9` and whitespace by a space, collapse spaces.
3. Lemmatize each word with the NLTK WordNet lemmatizer. The result is `noun_chunk`.
4. Drop the chunk if it has fewer than 1 or more than 5 words.
5. Drop a multi-word chunk that starts or ends with an NLTK English stop word. Drop a single stop word.
6. Drop the chunk if it contains " and " or " or ".

Grouping by `noun_chunk` gives 10,081 distinct terms.

### 2.4 Domain scoring

Each distinct term is sent to `gpt-5.2` with the same settings and a forced function call
`evaluate_cleantech_term`. The system prompt reads:

```
Evaluate term relevance to these domains:
- Clean Technology: Renewable energy, emissions reduction, clean transportation, energy efficiency, carbon capture
- Green Technology: Environmental protection, pollution control, sustainable practices, biodiversity
- Circular Economy: Recycling, reuse, waste management, resource efficiency, material recovery

Score 0.0-0.3: weak/no relevance | 0.4-0.6: moderate | 0.7-1.0: strong relevance
Generic business terms should score low.
```

The user prompt is `Evaluate: "{term}"`. The model returns three scores from 0 to 1:
`clean_tech_score`, `green_tech_score` and `circular_economy_score`. `max_domain_score` is their
maximum.

| Category | Rule | Terms |
|:--|:--|--:|
| `cleantech` | `max_domain_score` >= 0.7 | **3,452** |
| `unclear` | 0.3 <= `max_domain_score` < 0.7 | 2,783 |
| `not_cleantech` | `max_domain_score` < 0.3 | 3,846 |

The `cleantech` category is the seed list.

### 2.5 Properties of the 3,452 seeds

| Words | 1 | 2 | 3 | 4 | 5 |
|:--|--:|--:|--:|--:|--:|
| Seeds | 298 | 1,387 | 1,120 | 493 | 154 |

`max_domain_score` ranges from 0.70 to 1.00 with median 0.85. 3,159 seeds come from one source
and 293 from two to nine sources. Counted per source, where a seed can count more than once:

| IEA descriptions | IEA names | CTCN | CPC Y02 | IPC Green | EU Taxonomy | OECD | EU NZIA | UNIDO | Nature | ISO |
|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| 2,082 | 674 | 445 | 402 | 184 | 182 | 118 | 95 | 74 | 41 | 29 |

## 3. Steps 2 and 3: seed audit, review and split

**Audit.** The 3,452 seeds were the positives and 10,000 random patent noun chunks the contrast
negatives. A 5-fold cross-validated LightGBM on `patembed-large` embeddings scored every seed. The
bottom decile was flagged for review. The audit script documents this procedure. The pipeline
figure of 2026-07-08 records 345 flagged seeds.

**Review.** The cached review of 2026-06-12 holds verdicts on exactly 345 seeds by three models:
`gpt-5.5`, `claude-opus-4-8` and `gemini-2.5-pro`. Its keys are the `original_chunk` strings of
the seed list. All three models answered "no" for 48 seeds. 3,452 minus 48 gives the 3,404
audited seeds of the figure and of the build audit. Appendix A lists the 48 removed seeds.

**Split.** The 3,404 seeds were split into 2,989 train seeds and 415 evaluation seeds. The target
share of evaluation seeds is 12.5 percent. The split is stratified by k-means cluster with k = 40
on the seed embeddings crossed with a length bin of min(word count, 4). Train and evaluation seeds
are disjoint at spaCy lemma level. The evaluation seeds are excluded from the training expansion,
the negative mining and the decontamination. The build audit records these settings.

## 4. The patent corpus

The corpus extraction in force before 2026-07-15 dates from 2026-02-04. It queries PATSTAT for
applications from the EP and US offices that were granted. An application enters with a CPC code
under Y02A, Y02B, Y02C, Y02D, Y02E, Y02P, Y02T or Y02W, with an IPC Green Inventory code or with
an OECD ENV-TECH IPC or CPC code. This extraction was replaced on 2026-07-15.

`split_manifest.json` records 1,865,843 training patents and 5,000 test patents. `patent_id`
holds publication numbers such as `8650813` or `1769139`. The training file holds 1,227 distinct
ids of US plant patents (`PP...`) and reissues (`RE...`). Training and test share no `patent_id`.

## 5. Steps 4 and 5: candidates and positives

**Candidate pool.** The candidates are the 22.7 million distinct noun chunks of the corpus,
according to the pipeline figure.

**Gate.** The README written with the export states the selection rule: "AND-gate positive selection
(edit>=0.80 AND embed>=0.85)". The build audit records that all five configurations of the build
admit a positive only under AND(edit >= t, embedding >= 0.85). It also records that an OR rule
gave 0.24 precision and the AND rule 0.735 on the same seeds and pool. All five configurations
switch off morphological and lexicon expansion.

**Recomputation on the exported lists.** Edit similarity is `rapidfuzz.fuzz.ratio` divided by 100.
It was computed between each phrase and every seed `original_chunk`, lowercased, and the maximum
taken. Embedding similarity is the maximum cosine over the same seeds with freshly computed,
normalized `datalyes/patembed-large` vectors.

| List | Phrases | max edit >= 0.80 | max cosine >= 0.85 | Minimum max edit | Minimum max cosine |
|:--|--:|--:|--:|--:|--:|
| `seen_pos` | 10,049 | 10,049 | 10,040 | 0.80 | 0.6343 |
| `unseen_pos` | 1,158 | 1,158 | 1,157 | 0.80 | 0.8497 |

Against `noun_chunk` instead of `original_chunk`, 386 seen positives stay below 0.80. The nine
seen positives below cosine 0.85 are "adjacent selected heat exchangers" (0.6343), "attempt
component" (0.8500), "co 2 air quality" (0.7617), "energy harvesting components" (0.8500),
"i-type hydrogenated amorphous silicon layer" (0.7143), "inmate management" (0.8368), "refrigerant
flow rate" (0.7986), "splash system" (0.8499) and "variable speed drive mechanism" (0.6417). The
unseen one is "gas-treating apparatus" (0.8497).

**Size.** The pipeline figure records 10,947 `knee` positives. `seen_pos.json` holds 10,049
phrases. The manifest records `min_tokens` 2 and `max_tokens` 5. Every phrase in the four lists
has 2 to 5 words.

Positives are corpus phrases in their surface form. 993 of the 3,154 multi-word seeds share a
Porter-stem key with a `seen_pos` phrase.

**Precision.** The README written with the export gives LLM-panel positive precision "~0.735". The pipeline figure
of 2026-07-08 gives "panel precision 0.777". Section 9.2 reports the cached audit verdicts.

## 6. Step 6: hard negatives

The build audit describes the hard negatives. They come from edit, embedding, patent jargon,
non clean technology IPC and CPC and PATSTAT miners. A similarity band caps them: edit 0.60 to
0.90, embedding 0.70 to 0.80. They are decontaminated against the train seeds by four criteria and
scrubbed against the expansion of the evaluation seeds at Porter-stem level. The negative
vocabulary is downsampled to the length histogram of the positives. Only phrases with document
frequency 0 are removed. No floor of document frequency 10 applies. The audit rates the
noun-phrase filtering as partial, because some sources are jargon and stop-word tables.

The build audit records that a floor of document frequency 10 would reduce the `knee` hard
negatives from 95,527 to 13,532.

`seen_hn.json` and `unseen_hn.json` hold 76,421 and 19,106 phrases, together 95,527. The ratio
76,421 / 95,527 is 0.80000. The manifest records `phrase_split_ratio` 0.8 and `seed` 42. The build
audit records the split as random by phrase.

Recomputed against the seeds as in section 5, 0.22 percent of `seen_hn` and 0.19 percent of
`unseen_hn` reach cosine 0.85. 0.56 and 0.55 percent reach edit 0.80. The lowest maximum cosine
is 0.2122 and the highest is 0.9675.

## 7. Step 7: held-out gold

### 7.1 Derivation

The 415 evaluation seeds run through a separate expansion, as the build audit records.
`eval_unseen_gold_meta.json` records:

| Field | Value |
|:--|--:|
| `config` | knee |
| `n_eval_seeds` | 415 |
| `n_candidates` | 1,221 |
| `n_before_lemma_scrub` | 1,636 |
| `n_lemma_dropped` | 329 |
| `n_stem_dropped` | 29 |
| `n_final` | 1,278 |

`eval_unseen_gold.csv` holds 1,234 rows with the columns `phrase` and `lemma_key`.

### 7.2 Relation to `unseen_pos.json`

The 1,234 gold phrases have 74 one-word, 406 two-word, 501 three-word, 224 four-word, 27
five-word and 2 six-word entries. `unseen_pos.json` is exactly the set of the 1,158 gold phrases
with 2 to 5 words.

### 7.3 Disjointness by exact string

No phrase occurs in two of the four lists.

### 7.4 Disjointness by Porter stem

Each phrase was lowercased and stemmed word by word with NLTK `SnowballStemmer("porter")`. Two
tokenizations were tested.

| Pair | Whitespace tokens | Hyphen and punctuation as separators |
|:--|--:|--:|
| `seen_pos` phrases sharing a key with `unseen_pos` | 0 | 22 |
| `unseen_hn` phrases sharing a key with `seen_hn` | 216 | 330 |
| `unseen_pos` phrases sharing a key with `seen_hn` | 0 | 0 |
| `unseen_hn` phrases sharing a key with `seen_pos` | 0 | 0 |
| positives sharing a key with any hard negative | 0 | 3 |

The 22 positive pairs differ only by hyphens, for example "solid-state battery" against "solid
state battery" and "metal-air battery" against "metal air battery".

## 8. Step 8: test reservation and grounding

**Reservation.** 5,000 patents were reserved for testing before the training sentences were
drawn. The manifest records 5,000 test patents and 1,865,843 training patents.

**Grounding.** The build manifest written with the export records the sentence splitter `blingfire` and the stemmer
"porter (nltk snowball)". The pipeline figure records Aho-Corasick matching with at most 10
sentences per phrase. In the test split 6,534 of the 14,526 `seen_pos` match entries occur
literally in their sentence. The other 7,992 match by stem.

`split_manifest.json` records:

| Field | Value |
|:--|:--|
| `min_tokens`, `max_tokens` | 2, 5 |
| `max_sent_per_phrase` | 10 |
| `max_sent_sampling` | "per-phrase deterministic: Random(seed + deterministic_hash(phrase)); <=cap keeps all" |
| `min_sent_per_phrase` | 3 |
| `candidate_cap_per_phrase` | 500 |
| `phrase_split_ratio` | 0.8 |
| `patent_split_ratio` | 0.8 |
| `neg_to_pos_ratio` | 1.0 |
| `composition_floor_pct` | 5.0 |
| `easy_neg_prepass_patents` | 20,000 |
| `seed` | 42 |
| counts | `seen_pos` 10,049, `unseen_pos` 1,158, `seen_hn` 76,421, `unseen_hn` 19,106, `seen_en` 0, `unseen_en` 0, `train_patents` 1,865,843, `test_patents` 5,000 |

No phrase carries more than 10 labels in the training split. No phrase carries more than 10 in
the test split.

## 9. Measured properties

### 9.1 Sentence files

Both files have the columns `sent_id` (int64), `patent_id`, `text`, `split`, `section`,
`composition`, `seen_pos_matches`, `unseen_pos_matches`, `seen_hn_matches` and
`unseen_hn_matches`. `sent_id` is unique in each file.

| Property | Train | Test |
|:--|--:|--:|
| sentences | 362,049 | 11,252 |
| distinct `patent_id` | 190,054 | 2,822 |
| `section` claims | 295,036 | 8,783 |
| `section` abstract | 55,948 | 1,942 |
| `section` title | 11,065 | 527 |
| sentences with a seen positive | 47,503 | 5,856 |
| sentences with an unseen positive | 1,681 | 3,595 |
| sentences with a seen hard negative | 320,136 | 3,478 |
| sentences with an unseen hard negative | 9,710 | 890 |
| seen positive labels | 70,902 | 14,526 |
| unseen positive labels | 2,807 | 5,562 |
| seen hard negative labels | 342,009 | 3,918 |
| unseen hard negative labels | 10,034 | 911 |
| distinct seen positives labeled | 9,808 | 3,063 |
| distinct unseen positives labeled | 425 | 978 |
| distinct seen hard negatives labeled | 74,910 | 1,541 |
| distinct unseen hard negatives labeled | 3,036 | 377 |

| `composition` | Train | Test |
|:--|--:|--:|
| `only_1_neg` | 287,550 | 2,771 |
| `only_1_pos` | 29,102 | 3,112 |
| `multi_neg` | 26,180 | 358 |
| `multi_pos` | 11,782 | 3,921 |
| `pos1_neg1` | 4,088 | 385 |
| `multi_mixed` | 3,347 | 705 |

**Unseen labels in training sentences.** 425 unseen positives carry 2,807 labels in 1,681
training sentences. 3,036 unseen hard negatives carry 10,034 labels in 9,710 training sentences.
The README of the export instructs to leave the `unseen_*` columns of the training split unlabeled.

**No validation split.** The dataset has the splits `train` and `test` only.

**`patent_id` is not a document key.** An EP and a US publication can share a number.

### 9.2 Cached LLM audit of `knee`

The cached audit of 2026-06-18 holds verdicts `yes` or `no` from `gpt-5.5`, `claude-opus-4-8`
and `gemini-2.5-pro` on the same 1,507 phrases. 682 of the phrases are in the exported positive
lists, 691 are in the exported hard negative lists and 134 are in neither.

| Exported list | Phrases audited | Majority `yes` | Share |
|:--|--:|--:|--:|
| positives | 682 | 540 | 79.2 % |
| hard negatives | 691 | 132 | 19.1 % |

Examples of positives with a majority `no`: "environmental rebate", "hydrodynamic drag", "freight
trains", "distinct earning", "flowering capabilities", "carbon availability". Examples of hard
negatives with a majority `no`: "outer metal box", "residual volatiles", "significant parts",
"m voltage", "associated presentation functionality", "side dump rail car". Examples of hard
negatives with a majority `yes`: "resultant anion-exchange resin", "conventional three-way
catalytic converter", "removing sulfur dioxide", "passive thermal radiation control".

## 10. Questions

**Are all gold phrases intended to represent concepts specific to the clean technology domain?**
The seeds are the terms that `gpt-5.2` scored at 0.7 or higher on at least one of three domains:
clean technology, green technology and circular economy (section 2.4). The extraction prompt asked
for "both generic and specific terms" (section 2.2). The positives and the held-out gold are
corpus phrases admitted by surface and embedding similarity to these seeds (sections 5 and 7).
They are silver labels. The three-model panel accepted 79.2 percent of the audited positives by
majority (section 9.2).

**Are hard negatives meaningful phrases from other domains, or can they include general
expressions?** They are corpus phrases that resemble the seeds less than the positive gate
requires. They come from several miners, including patent jargon and non clean technology
classes (section 6). No step requires them to belong to a named other domain. The build audit
rates the noun-phrase filtering as partial (section 6). The panel examples in section 9.2
include general expressions such as "significant parts" and "m voltage". The panel judged 19.1
percent of the audited hard negatives as clean technology by majority.

**Is there documentation of the construction?** This document is the complete surviving record.
The construction is seed-based distant supervision in four stages: LLM-extracted seeds from ten
reference sources, expansion by edit AND embedding similarity, near-miss hard negatives and
grounding in patent sentences.

## 11. Not contained in any surviving record

- The pipeline code in its state of 2026-06-26 to 2026-07-02.
- The command that wrote the export.
- The train and evaluation seed lists of this build.
- The cleaned final positive and negative lists of `knee` before grounding.
- The prompt of the `knee` audit of 2026-06-18.

## 12. Records used

- The exported files.
- The executed seed extraction run of 2026-02-04 with its prompts, settings and counts.
- The cached verdicts of the seed review of 2026-06-12 and of the `knee` audit of 2026-06-18.
- The pipeline figure of 2026-07-08.
- The build audit of 2026-06-27 to 29.
- The corpus extraction of 2026-02-04.

The recomputations of sections 5 to 9 used `rapidfuzz`, `nltk`, `sentence-transformers` and the
model `datalyes/patembed-large`.

## Appendix A: the 48 seeds removed by the review

95% ethanol, CATL, IEA, TRL 11 for capture technology, X-ray fluorescence (XRF), aerosol
particles, air leakages, amine-based, ancillary services capabilities, buffer zones, building
controls, carbon content, closed loop, current densities, discharge times, electrodes, fine
particles, food packaging, frequency instability, fungal symbioses, hot compressed air, improved
recovery rate, lack of storage capability, less material, lowered chemical consumption, minimal
material losses, new cement, non-ferrous metals, organic materials, plastic packaging, pressure
swings, progress of tidal stream, recycling in mind, reduced battery capacity requirements, remote
sensing, repurpose, reusable mould, satellite-based monitoring, scarce materials, second-hand
goods, solvent is regenerated, steam leaks, sunlight, thermostatic control, transmission capacity,
transmission line, vehicle high voltage, virgin quality.
