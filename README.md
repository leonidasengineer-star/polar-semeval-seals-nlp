
[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](https://opensource.org/licenses/MIT)

# Seals-NLP: SemEval-2026 Task 9 POLAR Subtask 1

## Overview
This repository contains the code, experiments, and analysis for the **Seals-NLP** system submitted to **SemEval-2026 Task 9 POLAR Subtask 1** (binary polarization detection on English social media text).

We compare:
- Fully fine-tuned encoder-only transformers (BERT-base, DeBERTa-v3-large, **ModernBERT-large**)
- NF4 QLoRA fine-tuned open-weight LLMs (Gemma-3-27b-it, Qwen3-32b, EXAONE-4.0-32b)
- Zero-shot prompted LLMs (same models)

**ModernBERT-large** achieved the best macro-F1 in our comparison and ranked 32nd out of 44 submissions on the official English leaderboard.

## Requirements
- Python 3.10+
- CUDA 12.1+
- See `requirements.txt` for full dependencies

## Usage
1. Clone the repository:
```bash
   git clone https://github.com/leonidasengineer-star/polar-semeval-seals-nlp.git
   cd polar-semeval-seals-nlp
```
2. Install dependencies:
```bash
   pip install -r requirements.txt
```
3. Configure models in `configs/models_config.yaml`.
4. Run all experiments:
```bash
   python src/run_all.py
```
   Or run individual steps:
```bash
   python src/train_model.py
   python src/eval_model.py
   python src/predict_model.py
```

## Repository Structure
```
polar-semeval-seals-nlp/
├── configs/
├── data/
├── notebooks/
├── results/
└── src/
```

## Citation
```bibtex
@inproceedings{seals-nlp-semeval2026,
    title     = {Seals-{NLP} at {SemEval}-2026 Task 9: {A} Comparative Study
                 of Transformer Architectures for Polarization Detection},
    author    = {Smith, Minh and Seals, Cheryl},
    booktitle = {Proceedings of the 20th International Workshop on
                 Semantic Evaluation ({SemEval-2026})},
    year      = {2026},
    address   = {San Diego, CA, USA},
    publisher = {Association for Computational Linguistics}
}
```

## License
MIT