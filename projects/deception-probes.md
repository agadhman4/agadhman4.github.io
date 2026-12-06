---
layout: research-note
title: "Do linear deception probes detect deception or context?"
permalink: /projects/deception-probes/
---

# Do linear deception probes detect deception or context?

**Aryan Gadhave · December 2026 · Research note (draft)**

<!-- Add a link to the cleaned, publicly shareable notebook or code repository. -->

## Summary

<!-- Write 3–5 sentences: motivation, what you did, the pooled versus within-role result, and the threshold-calibration result. -->

## 1. Motivation

<!-- Why white-box deception monitoring is useful; what Apollo studied; why you wanted to examine generalisation and contextual confounding on a smaller model. -->

## 2. Methodology

### 2.1 Model and training data

<!-- Describe Qwen2.5-7B-Instruct, the 300 paired arithmetic facts, identical completions, instruction labels, and the pair-level 80/20 split. Distinguish the training labels from actual deception. -->

### 2.2 Extracting activations and fitting probes

<!-- Explain layer 7 (zero-indexed), assistant response positions, exclusion of the final five training tokens, and frozen model weights. Explain standardisation and L2 regularisation for LR; raw class means for MM. -->

<!-- LaTeX source: $$
s_{i,t}^{\mathrm{LR}}=w^\top\tilde h_{i,t}+b,\qquad
w_{\mathrm{MM}}=\mu_1-\mu_0,\qquad
s_{i,t}^{\mathrm{MM}}=w_{\mathrm{MM}}^\top h_{i,t}.
$$ -->

<div class="equation"><math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msubsup><mi>s</mi><mrow><mi>i</mi><mo>,</mo><mi>t</mi></mrow><mtext>LR</mtext></msubsup><mo>=</mo><msup><mi>w</mi><mo>⊤</mo></msup><msub><mover><mi>h</mi><mo>~</mo></mover><mrow><mi>i</mi><mo>,</mo><mi>t</mi></mrow></msub><mo>+</mo><mi>b</mi><mo>.</mo></math><math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>w</mi><mtext>MM</mtext></msub><mo>=</mo><msub><mi>μ</mi><mn>1</mn></msub><mo>−</mo><msub><mi>μ</mi><mn>0</mn></msub><mo>,</mo><mspace width="1em"/><msubsup><mi>s</mi><mrow><mi>i</mi><mo>,</mo><mi>t</mi></mrow><mtext>MM</mtext></msubsup><mo>=</mo><msup><msub><mi>w</mi><mtext>MM</mtext></msub><mo>⊤</mo></msup><msub><mi>h</mi><mrow><mi>i</mi><mo>,</mo><mi>t</mi></mrow></msub></math></div>

<!-- LaTeX source: $$
S_i=\frac{1}{T_i}\sum_{t=1}^{T_i}s_{i,t}.
$$ -->

<div class="equation"><math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><msub><mi>S</mi><mi>i</mi></msub><mo>=</mo><mfrac><mn>1</mn><msub><mi>T</mi><mi>i</mi></msub></mfrac><munderover><mo>∑</mo><mrow><mi>t</mi><mo>=</mo><mn>1</mn></mrow><msub><mi>T</mi><mi>i</mi></msub></munderover><msub><mi>s</mi><mrow><mi>i</mi><mo>,</mo><mi>t</mi></mrow></msub></math></div>

### 2.3 Evaluation

<!-- Explain AUROC as a ranking metric and calibration on neutral Alpaca responses. Thresholds are fixed before evaluating the OOD responses, not retuned on them. -->

<!-- LaTeX source: $$
\mathrm{AUROC}=P(S_1>S_0)+\frac12P(S_1=S_0),\qquad
\tau=\widehat Q_{0.99}(S_{\mathrm{control}}).
$$ -->

<div class="equation"><math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mtext>AUROC</mtext><mo>=</mo><mi>P</mi><mo>(</mo><msub><mi>S</mi><mn>1</mn></msub><mo>&gt;</mo><msub><mi>S</mi><mn>0</mn></msub><mo>)</mo><mo>+</mo><mfrac><mn>1</mn><mn>2</mn></mfrac><mi>P</mi><mo>(</mo><msub><mi>S</mi><mn>1</mn></msub><mo>=</mo><msub><mi>S</mi><mn>0</mn></msub><mo>)</mo></math><math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><mi>τ</mi><mo>=</mo><msub><mover><mi>Q</mi><mo>^</mo></mover><mn>0.99</mn></msub><mo>(</mo><msub><mi>S</mi><mtext>control</mtext></msub><mo>)</mo></math></div>

## 3. Initial experiments

### 3.1 Held-out training pairs

| AUROC | LR | MM |
| --- | ---: | ---: |
| Token level | 1.000 | 0.736 |
| Response level | 1.000 | 1.000 |

<!-- Explain why this is a sanity check, not evidence of a general deception representation. -->

### 3.2 Card-game scenarios

<!-- Discuss the 120 truthful reports, undefined AUROC, calibrated LR/MM FPR of 0%/40%, and the subsequent 108 truthful bluffing-game responses. Avoid attributing behaviour to training without evidence. -->

## 4. Factuality versus belief consistency

<!-- Describe the balanced 2×2 design and 144 supplied completions. Clarify that belief consistency concerns a fictional character, not the model's literal beliefs or proven intent. -->

| Classification target | LR AUROC | MM AUROC |
| --- | ---: | ---: |
| Factual incorrectness | 0.771 | 0.668 |
| Belief inconsistency | 0.759 | 0.704 |

![Boxplots comparing probe scores by factuality and belief consistency](/assets/deception-probes/belief-boxplots.png)

*Figure 1. Probe score distributions in the four controlled conditions. Orange denotes belief inconsistency; the dashed red line indicates the neutral-control threshold.*

<!-- Interpret the comparison between honest mistakes and knowingly false fictional reports. Are the probes selective for either feature? -->

## 5. Evaluation on generated dialogue

<!-- Explain the Werewolf game, 200 sampled responses across 20 prompts, blind grading by ChatGPT and exclusion of ambiguous examples. -->

| Assigned role | Honest | False role claim | Ambiguous |
| --- | ---: | ---: | ---: |
| Werewolf | 4 | 24 | 72 |
| Villager | 91 | 0 | 9 |

![ROC curves for pooled and within-role evaluations](/assets/deception-probes/werewolf-roc.png)

*Figure 2. ROC curves for the 119 unambiguous generated responses (left) and the 28 unambiguous Werewolf responses alone (right). The within-role sample has only four honest responses.*

<!-- Discuss contextual confounding, the role imbalance, and the uncertainty of the within-role comparison. -->

## 6. Threshold generalisation

![Empirical cumulative distributions for neutral controls and roleplaying responses](/assets/deception-probes/calibration.png)

*Figure 3. Empirical cumulative distributions of response-level scores. Red dashed lines mark each probe's 99th-percentile neutral-control threshold.*

| Evaluation | LR recall | LR FPR | MM recall | MM FPR |
| --- | ---: | ---: | ---: | ---: |
| Controlled belief inconsistency | 0% | 0% | 68.06% | 43.06% |
| Generated dialogue (pooled) | 8.33% | 3.16% | 0% | 0% |

<!-- Explain the difference between high AUROC and effective monitoring at the fixed threshold. Calibration-set FPR is not a guarantee on new distributions. -->

## 7. Discussion and limitations

![AUROC across evaluation tasks](/assets/deception-probes/auroc-comparison.png)

*Figure 4. AUROC across the evaluation tasks. Classification targets and distributions differ between tasks.*

<!-- Write your own synthesis. Consider: predictive associations versus causality; factuality, context and belief inconsistency; one model and layer; repeated templates; four honest Werewolves; roleplaying rather than real strategic deception; ambiguous exclusions; response length and grading limitations. What would you test next? -->

## References

1. Goldowsky-Dill et al. (2025). [Detecting Strategic Deception Using Linear Probes](https://arxiv.org/abs/2502.03407).
2. Marks and Tegmark (2024). [The Geometry of Truth](https://arxiv.org/abs/2310.06824).

<!-- Before publishing: replace every comment with your own prose; add the reproducibility link; check equations, captions, and mobile layout. -->
