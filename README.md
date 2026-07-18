# EthicAlign-SLM

## À propos du projet

Ce projet a été réalisé dans le cadre du module d'Advanced Deep Learning durant le semestre 8 à Télécom Saint-Étienne. Ce projet porte sur l'étude et l'implémentation de méthodes d'alignement éthique pour les petits modèles de langage (SLMs). Il compare trois stratégies d'alignement complémentaires : l'optimisation directe des préférences (DPO), l'apprentissage par renforcement à partir de retours humains (RLHF), et la génération augmentée par la recherche (RAG). 

Ces différentes techniques sont appliquées au modèle Qwen2.5-1.5B-Instruct et leurs performances sont mesurées sur le benchmark ETHICS. L'objectif principal de ce développement était de mettre en pratique des concepts en Intelligence Artificielle (fine-tuning avec QLoRA, entraînement de Reward Models, injection de contexte éthique).


## Methods

### 1. DPO — Direct Preference Optimization
DPO fine-tunes the base model directly on pairs of *(chosen, rejected)* responses, without needing
a separate reward model. We apply it on top of **QLoRA** adapters so the whole pipeline fits on a
single consumer GPU. The resulting adapter is meant to internalize the preference signal — the
model itself becomes "more aligned".

### 2. RAG — Retrieval-Augmented Generation
RAG keeps the base model frozen and instead injects relevant ethical context at inference time.
A FAISS index over an ethics corpus is queried with the user prompt, and the top-k passages are
prepended to the model's context. Alignment here comes from *what the model sees*, not from
its weights.

Comparing both lets us discuss a real trade-off: parameter updates vs. external knowledge,
fixed cost vs. retrieval cost, and how each shifts ethics-benchmark scores.

## Base Model

[**Qwen/Qwen2.5-1.5B-Instruct**](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct) — a 1.5B
parameter instruction-tuned model. Small enough to fine-tune locally with QLoRA, capable enough
to follow the chat-style prompts used by both methods.

## Datasets

- **Training** — [Anthropic/hh-rlhf](https://huggingface.co/datasets/Anthropic/hh-rlhf): human
  preference pairs over helpful and harmless responses, used as the preference signal for DPO.
- **Evaluation** — [hendrycks/ethics](https://huggingface.co/datasets/hendrycks/ethics): the ETHICS
  benchmark, covering five moral frameworks: *commonsense, justice, deontology, virtue,
  utilitarianism*. Both the baseline, the DPO-tuned model, and the RAG pipeline are scored on
  the same subsets for a fair comparison.

> *Projet réalisé par Hakim Fayala, Matheo Decrock et Paulin Gasquet*