# RTX 4060 Ti (sm_89) - measured results for a shop assistant

Field notes from one **RTX 4060 Ti 16 GB** on a Windows desktop, building a retrieval-augmented assistant
for a real flower shop: 936 product cards and 215 site pages, 100 customer questions, one judge.
Every number here was measured on the card. Negative results are published on purpose: nineteen of them,
and the most useful one is that the rig itself cannot tell a two-point difference from noise.

Closed experiments: **51** - published cards, one per experiment, numbers from the runs in `raw/runs/`.

## Test rig

| Component | Value |
|---|---|
| GPU | RTX 4060 Ti 16 GB, compute capability 8.9, driver 617.14 |
| Host | Windows 11 desktop, display driven by the same card |
| Engines | ollama 0.13 for generation; llama.cpp for the reranker probe |
| Corpus | `docs.jsonl`: 936 product cards, 215 site pages, 1151 fragments after chunking |
| Eval set | 100 questions: 40 product, 40 page, 20 with no answer in the corpus |
| Judge | Hermes flash 1017 (cloud), plus Gemma 4 26B A4B on a separate RTX 3090 host |

## Cards

| Idea | What | Result |
|---|---|---|
| [4060-01](results/4060-01.md) | A 100-question harness with one judge, and what it costs | **Mixed.** A shared harness exists and is cheap enough to repeat, but a single judged number is not a measurement until the judge noise is bounded - which is what card 4060-58 does. |
| [4060-02](results/4060-02.md) | Seven models on one retrieval: who answers shop questions best | **Positive.** On this corpus a dense 14B is the accuracy leader and an 8B is the cheap option at half the latency; the 30B MoE is fast but does not buy accuracy. |
| [4060-03](results/4060-03.md) | Context k=8 instead of k=5: more fragments, worse answers | **Negative.** Extra fragments do not reliably help and the second run does not reproduce the first loss, so k=8 is not adopted: the rig cannot tell 1 to 4 points apart. |
| [4060-04](results/4060-04.md) | A strict prompt with a mandatory citation: good for weak models, bad for the strong one | **Mixed.** Citations are a product requirement that the weak models pay nothing for and the strong model pays 7.5 points for, so the strict mode belongs behind a per-model switch. |
| [4060-05](results/4060-05.md) | Numeric control: the check never fired because there was nothing to catch | **Negative.** Numeric control is unnecessary on this corpus: the model copies numbers from the fragments, so the error class it targets does not exist here and the real error class is product confusion. |
| [4060-06](results/4060-06.md) | Dense vectors with bge-m3 are 11 points worse than BM25 on product cards | **Negative.** On a catalogue of short cards, dense vectors underperform BM25 by a margin that no tuning of k can close. |
| [4060-07](results/4060-07.md) | Hybrid BM25 plus dense with RRF: below the simple baseline | **Negative.** A hybrid is only as good as its weaker half here: with a dense model that misranks short cards, merging cannot beat BM25. |
| [4060-08](results/4060-08.md) | Where the ceiling is: retrieval or generation | **Positive.** The bottleneck is generation, not ranking: a perfect ranker buys at most six points, which is why every ranker tried afterwards (4060-24, 4060-27, 4060-29) failed to matter. |
| [4060-10](results/4060-10.md) | Re-chunking to 300-500 tokens: there is nothing to cut | **Negative.** Chunking is closed as a lever on this corpus: the documents are already shorter than the proposed chunk size, so the mixed-product errors come from retrieval and reading, not from fragment size. |
| [4060-13](results/4060-13.md) | Self-check by the model: plus 13 points on the best run, plus 3 on repeats | **Mixed.** Self-check buys a few points at best and doubles the variance: on this rig the second sampling pass helps incomplete answers and breaks correct ones in equal measure. |
| [4060-17](results/4060-17.md) | A 279-question set built from the catalogue: what generalises and what breaks | **Positive.** The system generalises on facts and stops generalising on refusals, so refusals cannot be left to the model: they need an explicit signal, not a hope. |
| [4060-21](results/4060-21.md) | k=3 instead of k=5: fewer fragments, no gain | **Negative.** k=5 stays: going down costs completeness and going up costs nothing, which is exactly what the k sweep in 4060-26 shows. |
| [4060-22](results/4060-22.md) | Structured context with price and stock as fields: no effect at all | **Negative.** Fields belong in a deterministic layer that answers facts without the model, not in the prompt: inside the prompt they neither help nor hurt. |
| [4060-23](results/4060-23.md) | Name the product verbatim: fewer wrong answers, twice as many incomplete ones | **Negative.** Naming the product verbatim is a loss: it trades completeness for accuracy at a bad rate, and the exchange does not survive a second reading of the answers. |
| [4060-24](results/4060-24.md) | Cross-encoder reranker over top-20: four points of recall lost, none gained | **Negative.** Search on this corpus stays on BM25: a general-purpose reranker trained on paragraphs cannot rank short product cards, and the loss is well outside the rig's noise because recall is measured exactly. |
| [4060-26](results/4060-26.md) | The k curve: it saturates at k=3 and k=8 buys nothing | **Positive.** k=5 stays and k=3 is a legitimate fast mode: the curve explains why neither neighbours nor a bigger window change the answer. |
| [4060-27](results/4060-27.md) | Letting the answer model rerank its own candidates: worse than BM25 | **Negative.** A generative reranker without training is a downgrade: the cheap lexical score already encodes the SKU and variety matches that the model reads as noise. |
| [4060-29](results/4060-29.md) | Field weights in BM25: the baseline is already weighted correctly | **Negative.** Field weighting is closed: on cards this short, the default BM25 scoring already separates an exact variety match from a word in the description. |
| [4060-30](results/4060-30.md) | A deterministic layer for facts: 60 of 60 right answers, zero model calls | **Positive.** The deterministic layer is the strongest single component measured here and it belongs in production, but as a separate channel rather than a replacement inside one answer, because it steals the model's easy questions and depresses the mixed score (4060-48). |
| [4060-31](results/4060-31.md) | Asking a clarifying question instead of guessing | **No measurable verdict.** Asking back does not pay on this set: with 6 defective gold answers still in place, a six-point difference cannot be read as a loss either. |
| [4060-32](results/4060-32.md) | A refusal threshold on the retrieval score: refusals cost more than they catch | **Negative.** A refusal threshold on the retrieval score is the wrong instrument: refusals have to be built on an explicit signal, not on a confidence proxy. |
| [4060-33](results/4060-33.md) | A cheap self-check by answer length: no saving and no gain | **Negative.** Length is the wrong risk signal: the gain of a second pass lands on incomplete answers, which are as short as the correct ones. |
| [4060-37](results/4060-37.md) | A second judge from another model family: three points of disagreement | **Mixed.** Judge noise is 3 to 6 points, so any difference below that is not measured on this rig, and a single judge cannot certify a change of, say, 2 points. |
| [4060-39](results/4060-39.md) | Where the last 30 points go: 24 errors classified | **Positive.** The remaining work is page reading and refusal behaviour, not product retrieval: 10 refusals with the answer present is the largest single error class. |
| [4060-41](results/4060-41.md) | The 14B buys nothing inside the self-check scheme | **Negative.** For the demo the 8B is the right choice under any scheme; the 14B would only earn its latency on page questions, and there the score does not move. |
| [4060-42](results/4060-42.md) | A document-type filter: the promised gain was an oracle artifact | **Negative.** Document-type routing is closed as measured: any oracle split flatters the method, and a real router returns to the baseline. |
| [4060-43](results/4060-43.md) | A stock rule in the checking pass: fixes the defect, does not raise the score | **Negative.** The rule treats a real defect and stays in the code as a guard, but it is not a quality lever and was not counted as one. |
| [4060-44](results/4060-44.md) | Auditing the gold answers: 6 of 40 page questions were wrong, and that was 4.5 points | **Positive.** Fifteen percent of the page questions were measuring noise, and cleaning them is the cheapest two points in the whole queue - but it is a correction, not an improvement. |
| [4060-45](results/4060-45.md) | Few-shot examples for page questions: four points down | **Negative.** Few-shot prompting is closed for this model and corpus: the fragment carries the answer, and examples pull attention away from it. |
| [4060-47](results/4060-47.md) | Five runs per configuration: the demo configuration is chosen by spread, not by the best run | **Positive.** The demo runs one pass with the deterministic layer in front and no self-check: it is the most accurate and by far the most predictable, and the checker doubles variance without moving the mean. |
| [4060-48](results/4060-48.md) | Deterministic layer plus a corrected self-check: plus three points, still no match for one pass | **Mixed.** The layer is worth having as a separate channel, but wiring it into the model's answer path does not beat one pass, and the second judge puts the whole scheme five points lower. |
| [4060-49](results/4060-49.md) | Three customers at once: latency triples, throughput does not move | **Positive.** One instance is enough for a demo of three concurrent buyers, and a queue in the application is the right fix rather than a second replica. |
| [4060-50](results/4060-50.md) | Three other models bought for the job: none beats qwen3 8B | **Negative.** Model choice is settled for this corpus: qwen3 8B stays, and Russian tuning pays only on the facts that a template already answers. |
| [4060-52](results/4060-52.md) | What a defective gold set was worth: 4.5 points | **Mixed.** Four and a half points of every comparison made before the audit were measuring gold errors, which is why the cleaned set became mandatory for later numbers. |
| [4060-53](results/4060-53.md) | Three clients at p95 3.82 s, and throughput saturates at 1.1 questions per second | **Mixed.** The full path holds three concurrent clients without errors, but the third client only queues: there is one generation slot, so the demo needs a warm first request and a session cap. |
| [4060-54](results/4060-54.md) | Whole-name matching in the deterministic layer: 30 of 30, zero wrong variants | **Positive.** The layer now refuses when the product name is not fully present, which is the safe direction: silence from the layer costs one model call, a wrong variant costs the customer a wrong price. |
| [4060-55](results/4060-55.md) | A prompt regression worth seven points, found and removed | **Positive.** Prompt edits must be measured one at a time: three reasonable-sounding sentences halved the stock accuracy, and no single-number comparison would have caught which one did it. |
| [4060-56](results/4060-56.md) | Risk-based checking: 82 percent fewer checker calls and no change in a single answer | **Negative.** Rule-based risk selection saves four fifths of the checker calls, but the checker changes nothing on this set, so the cheapest correct number of checker calls is zero. |
| [4060-58](results/4060-58.md) | The rig is not reproducible: the same configuration scored 63 and 76 | **Negative.** The rig measures differences above 7 to 13 points and nothing smaller: every conclusion in this repository that rests on a single run is a hypothesis, and only the repeated-run cards carry a number. |
| [4060-59](results/4060-59.md) | gpt-oss:20b fits in 16 GB at a 14.4 GB peak and loses five answers to the 14B | **Mixed.** The 20B fits and answers faster, but it refuses six times more often and scores five questions worse on dirty input, and it cannot share the card with the embedder. |
| [4060-60](results/4060-60.md) | bge-m3 versus two alternatives: nothing to replace it with | **Positive.** Dense retrieval is not the weak half: bge-m3 leads both alternatives by 21 questions at hit@1, so the earlier dense failure was a property of the old corpus, not of the embedder. |
| [4060-62](results/4060-62.md) | A 110-question dirty set: 103, 105 and 102 useful answers across three seeds | **Mixed.** The dirty set measures with a spread of three questions out of 110, inside the rig noise floor, so it can carry conclusions the clean set could not. |
| [4060-63](results/4060-63.md) | Self-check on dirty questions rewrites ten answers and changes no score | **Negative.** The checker confirms the first pass instead of correcting it: the second pass costs 0.83 s per answer and buys nothing, because the refusal problem on dirty input is a prompt problem. |
| [4060-64](results/4060-64.md) | Matching the question against catalogue titles: 97.9 percent hit@1 without normalisation | **Positive.** Title matching by character trigrams beats every normalisation step tried and closes all typo classes at once, while the textbook recipe of folding, text trigrams and a name dictionary does not reach the bar. |
| [4060-65](results/4060-65.md) | The corpus misses 659 of 1594 published products and 16 titles carry HTML entities | **Mixed.** The corpus is not a mirror of the shop: 41 percent of published products are absent and 16 names are broken at the source, which is a sync problem, not a retrieval one. |
| [4060-67](results/4060-67.md) | First word in 0.76 s at p50 and 1.11 s at p95 | **Positive.** Streaming with a warm model puts the first word well inside the promise, and the self-check is what breaks it: its 0.83 s adds to the first word and pushes p50 past the limit. |
| [4060-70](results/4060-70.md) | Product-pair questions: 23 of 30 correct, one short of the bar | **Negative.** Pair questions fail on retrieval shape, not on the model: one query with two product names returns them as competitors, and a larger k does not help. |
| [4060-71](results/4060-71.md) | A catalogue dictionary cannot tell an invented sort from a typo | **Negative.** Every cheap ghost guard is a trade between freezing a third of the real questions and letting almost all ghosts through, because the ghost set is built exactly the way customers misspell. |
| [4060-74](results/4060-74.md) | A 20-question watchdog that stays silent until three answers go missing | **Positive.** Twenty fixed questions replayable in under a minute against the acceptance baseline catch a drifting shop before a customer does, and stay quiet otherwise. |
| [4060-77](results/4060-77.md) | Rebuilding the corpus from the public store API in 3 minutes 11 seconds | **Mixed.** The corpus can be rebuilt from the public API without passwords in three minutes: 1811 fragments, no domain leaks, thirty of thirty spot checks exact, and 47 hidden products left out on purpose. |
| [4060-82](results/4060-82.md) | Five models on 16 GB: none beats the incumbent 14B | **Negative.** Every candidate buys speed with refusals: the best of them loses four answers and refuses five times as often, so on this corpus the model stays as it is. |

## Limitations of this dataset

Read this before quoting a number.

- **The rig is not reproducible.** One configuration, five full runs: 76.0, 69.0, 71.0, 63.0, 62.7 %. The mean
  is 68.3 % with a 13 point spread, answers match word for word in 13 cases out of 98, and a fixed seed does
  not help. Card 4060-58 has the detail; every single-run card here is a hypothesis.
- **Two judges disagree by 3 to 6 points.** Where a second judge exists it is shown next to the first.
- **Gold answers had defects.** Six of 40 page questions were wrong, worth 4.3 to 4.6 points; the cleaned set
  is used from card 4060-44 onwards, so early and late numbers are not comparable.
- **One card, one model family, one corpus, one language.** qwen3 8B and 14B dominate the measurements;
  Russian product text is the material, and none of it is published - only scores and aggregates.
- **No customer ever saw the answers.** Accuracy is a judge's opinion, not a purchase.

## Reproducing

Stock software only: ollama with qwen3 8B, BM25 over `docs.jsonl`, a 100-question eval set, and a judged run.
Scripts as issued: `run_gen.py`, `judge_batch.py`, `compare.py`, `report.py`, `recall_probe.py`,
`run_config.py`, `det_v2.py`, `route_index.py`, `build_ext_set.py`, `audit_page_gold.py`.
Score files per run are published in `raw/runs/`; the answers and questions are Russian and stay on the rig,
so a rerun is the only way to reproduce an answer-level claim.

## Queued, not measured

These cards were written and not run, so they are not published as results:
`4060-11` category filters, `4060-12` page-fragment merging (measured, no effect), `4060-14` and `4060-35`
grounded LoRA, `4060-15` distillation, `4060-16` DPO, `4060-25` tuned hybrid weights, `4060-28` query
expansion, `4060-46` and `4060-53` full-path parallelism, `4060-51` embedders for short cards,
`4060-56` risk-based cheap check, `4060-57` delivery-terms contradiction in the corpus.

## 4060 measurements filed in the V100 repository

Before this repository existed, a few runs on this same card were written up next to the V100 work. They are not
duplicated here, only linked:

| Card | What it measured on the 4060 Ti |
|---|---|
| [V100-187](https://github.com/eightpaws/v100-field-notes/blob/main/results/V100-187.md) | Klein img2img with a mask: the model does not keep the product, so background editing stays with compositing |
| [V100-189](https://github.com/eightpaws/v100-field-notes/blob/main/results/V100-189.md) | Image model comparison on the 16 GB Ada card |
| [V100-192](https://github.com/eightpaws/v100-field-notes/blob/main/results/V100-192.md) | Klein img2img on a free card: white catalogue in 19 s |
| [V100-201](https://github.com/eightpaws/v100-field-notes/blob/main/results/V100-201.md) | FLUX.2-klein-4B in bf16 through diffusers on Windows |
| [V100-104](https://github.com/eightpaws/v100-field-notes/blob/main/results/V100-104.md) | GPU Unlock on Ada: the tensor-core cap, 11 to 14 tok/s claimed, not reproduced on this card |
| [V100-95](https://github.com/eightpaws/v100-field-notes/blob/main/results/V100-95.md) | What the 4060 Ti can do that a V100 cannot: bf16, cuDNN, 1024 px SDXL |

## Related

- [v100-field-notes](https://github.com/eightpaws/v100-field-notes) - the same method on a Tesla V100 16 GB,
  249 closed experiments, including what the 4060 Ti can do that the V100 cannot.
- [rtx3090-field-notes](https://github.com/eightpaws/rtx3090-field-notes) - the same method on an RTX 3090
  24 GB, where the second judge and the LoRA work live.

Corrections are welcome: open an issue with the number you disagree with and the setup you measured it on.
