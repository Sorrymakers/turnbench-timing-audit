# Do Aligned Scores Respect the Audio Deadline?
## Auditing Neural Interruption Detection at 200 ms

**Yizheng Ren** · East China Normal University, Shanghai, China · Research preprint v1.1

[Read the paper (PDF)](paper.pdf) · [Explore the results](results/README.md) · [Citation](CITATION.cff)

When a listener starts speaking over a voice agent, the agent may have only 200 ms to decide whether to yield the floor. How can we check that a detector made its prediction using only the speech available by then?

**Correcting the timestamps recovered the same model choice as truncating the audio in all 13 English holdouts. Individual scores could still depend on future speech.** For WavLM Base Causal, cutting the audio after frame alignment changed ROC-AUC by just −0.000063, yet 897 of 3,524 scores moved by more than 0.01.

### Can recalibration recover the same decisions?

On English TurnBench, truncating the audio flipped the order of **9.59% of positive–negative pairs** for WavLM Base Causal. Ranking gains and losses nearly canceled. The detector ranked 50,899 additional pairs correctly and 50,966 previously correct pairs incorrectly.

At a 5% target false-positive rate, a shared cutoff per fold gave 131 different decisions out of 3,524. Calibrating each condition separately left 118 differences. Even choosing each group's aligned cutoff **after seeing the strict decisions** left 96 disagreements. This last comparison measures the limit of a single cutoff per group on these events.

[Ranking counts](results/rank_reversals.csv) · [Threshold analysis](results/threshold_limits.csv) · [Original release](https://github.com/Sorrymakers/turnbench-timing-audit/releases/tag/v1.0)

### What the audit checks

<p align="center">
  <img src="figures/clock.png" width="560" alt="The export reads a frame 200 ms late. The aligned read can still include later audio in the input block. The strict read ends the audio at the frame boundary.">
</p>

1. **Replay** the released scoring pipeline and check its agreement with the public English scores.
2. **Align** the readout with the last complete 40 ms frame at or before the deadline. A block model may still receive later audio.
3. **Cut** both audio channels at the frame boundary before resampling and restrict speaker attribution to the available history.

A separate test keeps the prefix identical and replaces only the next 200 ms with audio from a different speaker group. This holds the input length and the read index fixed.

### Findings across three corpora

![Replay, aligned and strict ROC-AUC for the English and Spanish comparisons, and the distribution of absolute score changes after alignment on English audio.](figures/effects.png)

| Evaluation | Observations |
| --- | --- |
| **TurnBench v2 development set** · 38 English conversations | Of three frozen systems, WavLM Large Anchor ranked first under replay. ESPnet ranked first after alignment and under strict truncation. At a 5% target false-positive rate, selection using strict scores detected **41 more interruptions with 13 more false alarms** than selection using the original cache. |
| **HCRC Map Task** · 128 controlled clips | After alignment, replacing future speech changed **43/128 Base scores** and **0/128 Anchor scores** by more than 0.01. At the 10% calibration target, the swap changed whether Base triggered in 10 clips. These flips measure sensitivity to the continuation. |
| **UBA Games** · 635 Spanish events | Anchor AUC fell from **0.7847 to 0.7038** under strict truncation. It retained the highest point estimate among the three systems. The English ranking change did not recur. |

The English choices come from leave-one-speaker-component-out comparisons on the public development set. Both selection routes use strict scores for threshold calibration and held-out evaluation. The 13 folds share calibration data. The candidate set was informed by public standings. This analysis covers a fixed decision point and three implementations at [TurnBench revision 74fde1c](https://github.com/SesameAILabs/turnbench/tree/74fde1c4db2bad25ffd57ce4652034ca289cc2b9). It does not evaluate the private test leaderboard or measure device latency.

### Prior work and scope

Jitendra Prajapati (infinityscroll) documented the five-frame WavLM export offset and the Anchor cache comparison in [TurnBench issue #6](https://github.com/SesameAILabs/turnbench/issues/6) and proposed an export fix in [pull request #7](https://github.com/SesameAILabs/turnbench/pull/7). This study builds on that public observation by comparing saved-score corrections with waveform truncation, testing sensitivity to future speech, measuring model-selection consequences and checking transfer to Spanish dialogue.

The paper also discusses [TurnBench](https://arxiv.org/abs/2608.25218), [the analysis motivating the v2 decision points](https://arxiv.org/abs/2612.05869), [raw-audio prefix tests](https://ampixa.com/blog/beating-turnbench-v2-with-strictly-causal-wavlm-and-whisper/) and [future-dependence tests in sequence models](https://arxiv.org/abs/2610.31522).

### Files and citation

- [Paper](paper.pdf) — six-page research preprint with methods, uncertainty estimates and limitations.
- Companion figures — [audio deadline](figures/clock.pdf) and [cross-corpus results](figures/effects.pdf).
- [Aggregate CSV tables and data dictionary](results/README.md) — seven summary files covering the audit and the post hoc checks. Recordings, event-level scores, model weights and inference code are outside this release.

To cite the preprint, use [CITATION.cff](CITATION.cff) or the following entry.

```bibtex
@unpublished{ren2026aligned,
  author = {Ren, Yizheng},
  title  = {Do Aligned Scores Respect the Audio Deadline? Auditing Neural Interruption Detection at 200 ms},
  year   = {2026},
  note   = {Research preprint, version 1.1}
}
```
