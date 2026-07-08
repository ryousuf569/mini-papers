# mini-papers

Short technical write-ups from ongoing research work, documenting real experiments 
including negative results, debugging processes, and fixes — not just polished conclusions.

## Wat.AI — Sentiment & Regime Detection (`insight-pulse` branch)

Three linked write-ups tracking the evolution of a FinBERT sentiment + HMM regime 
detection pipeline for the Waterloo AI Institute:

1. **[FinBERT Sentiment Analysis: Problems + Solutions](../../blob/insight-pulse/humanizer/insightpulse.pdf)**
   Diagnoses why FinBERT misreads macroeconomic headlines (68.1% → 77.9% accuracy after a 
   calibration head), fixes a decision-rule bug that dumped everything into "neutral," and 
   corrects an HMM regime-labeling bug that randomly swapped bull/bear clusters across 
   training runs.

2. **[Can Neural Engagement Predict Market Impact?](../../blob/insight-pulse/humanizer/neural_engagement_market_impact.pdf)**
   A validation experiment testing whether TRIBEv2 (a brain-encoding model) activation on 
   financial headlines correlates with market impact. Clean null result across two 
   statistical tests and whole-cortex analysis, attributed to a training-population 
   mismatch — documented as a negative result rather than discarded.

3. **[FinBERT Fine-Tuning: Moving Off 113 Hand-Labeled Headlines](../../blob/insight-pulse/humanizer/fine_tune_finbert.pdf)**
   The next step: migrating from a 113-headline hand-labeled set to a 61,000-headline 
   corpus (FinMarBa) with purged walk-forward cross-validation to eliminate look-ahead 
   leakage in financial time-series splits.

Read in order for the full arc: initial bugs → a ruled-out approach → the current scaling plan.
