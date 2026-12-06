# Linear deception probes

This notebook accompanies [Deception or Context? Evaluating Linear Probes Out of Distribution](https://agadhman4.github.io/projects/deception-probes/).

- `experiments.ipynb`: the experimental notebook, with cell outputs removed.
- `werewolf_labelled.csv`: original sampled fictional-game transcripts and blind labels (0 = accurate role disclosure, 1 = explicit false role claim, -1 = ambiguous or evasive).

Run the notebook with a GPU with adequate memory for the FP16 7B model. It downloads Qwen2.5-7B-Instruct and Alpaca from Hugging Face; no access token is required for the public model. The fixed labelled dataset is loaded by default to reproduce the original evaluation. Fresh samples can differ and need fresh labels.

The experiments test association in fictional roleplay, not causal evidence of real-world deception. See the write-up for methods and original results.
