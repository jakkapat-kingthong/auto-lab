# Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE

> ArXiv | 2026-12-23 | paper 5

Mixture-of-experts (MoE) models activate few experts per token yet keep all routed experts in memory, so one fixed checkpoint cannot serve diverse memory budgets. Training separate checkpoints per tier multiplies storage, whereas width-sliced supernets distort pretrained projections, one-shot pruners break reasoning closure, and conventional joint distillation can disrupt correct predictions at sm...

→ [http://arxiv.org/abs/2612.37744v1](http://arxiv.org/abs/2612.37744v1)
