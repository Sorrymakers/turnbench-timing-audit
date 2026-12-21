# Reading the results

[Paper](../paper.pdf) · [Overview](../README.md) · [Cross-corpus summary](../figures/effects.pdf)

All seven tables are aggregate summaries. Scores and AUC use a 0–1 scale. Counts refer to events, clips or held-out components as indicated. The systems are WavLM Large Anchor (`anchor`), WavLM Base Causal (`base`) and mixed-channel ESPnet TurnTaking (`espnet`).

| File | Paper location | Unit of each row |
| --- | --- | --- |
| [auc.csv](auc.csv) | Tables III and V | One corpus and system |
| [english_score_changes.csv](english_score_changes.csv) | Section V-A at tolerance 0.01 | Two reads of a system on the same events |
| [hcrc_interventions.csv](hcrc_interventions.csv) | Table II | One system and read, over 128 clips |
| [english_selection.csv](english_selection.csv) | Table IV and the post hoc retimed-cache check | One selection rule and target false-positive rate |
| [english_matched_fp.csv](english_matched_fp.csv) | Section V-E, pooled ROC check | One system at a given false-alarm count |
| [rank_reversals.csv](rank_reversals.csv) | Section V-A | English Base, pooled or within conversation and channel |
| [threshold_limits.csv](threshold_limits.csv) | Table I and Section V-A | Base, one corpus and calibration target |

### New in v1.1

Both summaries compare WavLM Base Causal scores at the same frame, first with the full aligned block and then with the strict prefix.

- **Rank reversals.** A correctly ordered pair scores an interruption above a negative event. Neither read has ties across classes in this comparison. The reversal fraction uses the sum of gains and losses divided by all eligible pairs. The AUC change uses gains minus losses divided by the same count. Pairs share events. The restricted row includes only pairs from the same conversation and channel.
- **Threshold limits.** Common and separate cutoffs use calibration groups outside each held-out group. The common cutoff is fitted on strict scores. The post hoc minimum holds strict decisions fixed and tries every distinct threshold partition of each held-out group's aligned scores, including flagging all or none. We sum the group minima. Only strict decisions retain the original target calibration in this diagnostic. Counts measure disagreements between decisions, not errors against human labels.

## Audio available at each read

At 25 Hz the evaluation frame ends on the last 40 ms grid boundary at or before 200 ms after the listener begins to speak. The warm-up spans five frames. To correct an early export, the scorer reads five positions earlier in the stored sequence.

| Column or read | Meaning |
| --- | --- |
| `cache` | Published English scores with the original time mapping. |
| `replay` | Local inference under the original mapping and preprocessing. |
| `retimed_cache` | Published WavLM scores read five slots earlier. ESPnet keeps its original cache. Empty cache fields on UBA Games indicate that no official Spanish scores were used. |
| `aligned` | Correct frame, retaining the Base input block. For Anchor use the retimed cache in English and the aligned window in Spanish. For ESPnet use replay. |
| `prefix_energy` | ESPnet with speaker attribution based on the available energy history, keeping the replayed neural prediction. |
| `strict` | Audio ends at the chosen frame before any resampling. Speaker attribution uses only information available by then. |

### Ranking and absolute score changes

TurnBench development has 333 interruptions and 3,191 backchannels or non-content sounds. UBA Games has 416 interruptions and 219 overlapping backchannels. Compare changes within a corpus because annotation rules differ. The Spanish pool includes 27 pilot events.

AUC pools all eligible events and gives half credit for ties. The two confidence limits in `auc.csv` apply to **strict minus replay**. They are unadjusted percentile intervals from 10,000 paired bootstrap draws of speaker-connected components, with seed 205. Values are rounded independently.

Absolute changes compare the final event scores from reads A and B. The last column counts changes strictly greater than 0.01. For Base, the strict comparison with the retimed cache yields 895 changes. Comparing strict with the locally aligned full block yields 897. It is the second comparison that gives the AUC difference of −0.000063. A score change does not imply an error.

### Future audio and actions

The HCRC prefix is fixed through +200 ms. The subsequent 200 ms is replaced by a different group's audio or by silence. The two score columns count absolute changes above 0.01 at +200 ms. The three flip columns count changes in whether **any** of five reads (40, 80, 120, 160, 200 ms) exceeded the cutoff after the swap. Thresholds were calibrated from strict acknowledgment scores in the other 15 groups. This intervention tests dependence on future speech without assigning new interruption labels to edited clips.

### Selection and false alarms

Each English fold holds out a connected component of speakers. The other 12 components select the highest-AUC system according to `choice_by`. All routes calibrate and evaluate with strict scores. The three fold-count columns sum to 13 in each row. The 13 held-out components partition the same 3,524 events, including one component with no positives. TP and FN sum to 333, and FP and TN sum to 3,191. Do not sum the events across selection rules or calibration targets.

At a target of 5%, comparing the strict choice with the cache choice gives **100 − 59 = 41 additional detections** and **168 − 155 = 13 additional false alarms**. One component contributes 21 net detections. The retimed-cache choice was checked post hoc. The separate matched-FP table uses pooled strict scores and all English labels to inspect the ROC curves at equal false-alarm counts. These are descriptive comparisons, not held-out threshold estimates.

## Source material

- [TurnBench v2 rules](https://github.com/SesameAILabs/turnbench/blob/74fde1c4db2bad25ffd57ce4652034ca289cc2b9/docs/V2.md), [Mundo AI development data](https://huggingface.co/datasets/mundo-ai/turn-benchmark-dev), [public score cache](https://huggingface.co/datasets/freemanjiang/turnbench-baseline-probs/tree/e3cd4caa2a45b85ef4d6714d79d5c7c40471ae79).
- [WavLM weights](https://huggingface.co/ZhuoyanTao/causal-wavlm-turn-taking/tree/104306b05e6e7cb44b38576d51f64a0743c077b6) and [ESPnet weights](https://huggingface.co/espnet/Turn_taking_prediction_SWBD/tree/cc4ec6446237bcc8700ddfa92f75499a2902578e).
- [HCRC Map Task corpus description](https://doi.org/10.1177/002383099103400404), Anderson et al. (1991).
- [UBA Games Corpus v1.1](https://hdl.handle.net/11336/191235), A. Gravano, J. E. Kamienkowski and P. Brusco (2023), [CC BY-NC-SA 2.5 AR](https://creativecommons.org/licenses/by-nc-sa/2.5/ar/). The study filtered and segmented annotated dialogues and truncated audio for evaluation. Source audio and annotations remain with their providers.
