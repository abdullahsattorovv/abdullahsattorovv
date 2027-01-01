# Abdullah Sattorov

**Machine Learning Engineer · AI Researcher**

Machine Learning Engineer at **verido.ai** (since Sept 2024) and BSc student in Artificial Intelligence at the Polytechnic Institute of Tajik Technical University, Tajikistan (since Sept 2023). I build and evaluate ML systems with a focus on **reliability and measurable generalization** — probability calibration, uncertainty quantification, dataset-shift monitoring, and inference engineering.

[Portfolio](https://abdullahsattorovv.github.io/portfolio/) · [arXiv:2603.05276](https://arxiv.org/abs/2603.05276) · [LinkedIn](https://www.linkedin.com/in/abdullah-s-97ba17285) · [Email](mailto:abdullahsattorovv@gmail.com)

---

## Research & Engineering Focus

- **Reliable & Calibrated ML:** probability calibration (Brier score, ECE), class-conditional conformal prediction, dataset-shift detection, and label-free accuracy estimation.
- **Computer Vision & Inference Systems:** pixel-space visual prompting for frozen OCR models, browser-side inference with ONNX Runtime Web, FastAPI serving, Docker, and Python/JS parity testing.
- **Reinforcement Learning & Interpretability:** transformer induction-head ablations, AlphaZero-style MCTS verified against exact solvers, neuroevolution vs. PPO under domain shift, and online learning.

## Publication

S. Samandarov, N. Ismoiljonov, **A. Sattorov**, T. Sabyrbayev. **[Whispering to a Blackbox: Bootstrapping Frozen OCR with Visual Prompts](https://arxiv.org/abs/2603.05276)**, *arXiv:2603.05276*, 2026.

- Introduces a pixel-space diffusion visual-prompting preprocessor trained via a four-stage behavioral-cloning curriculum over stochastically explored improvements, adapting inputs for frozen EasyOCR without weight updates.
- Reduces Character Error Rate by **8.0% absolute (10.6% relative)** on **300,000** degraded synthetic text images, outperforming hand-engineered baselines such as CLAHE.

## Selected Work

### Reliability, Monitoring & Applied ML

| Project | Summary & Verified Findings | Links |
| --- | --- | --- |
| **shiftwatch** | Python library (`DriftMonitor`) and CLI benchmarking `PSI`, `KS`, `MMD`, and classifier two-sample tests plus label-free accuracy estimation (`AC` vs. `ATC`). Shows standard `PSI > 0.2` fires **100%** false alarms on no-shift trials (window size 100), while `ATC` cuts random-forest estimation MAE from **0.361 to 0.163** (and documents failure cases on logistic regression). | [Code](https://github.com/abdullahsattorovv/shiftwatch) |
| **radiolens** | Clinical ML benchmark, FastAPI inference server, and ONNX Runtime Web imaging viewer (6 pretrained medical imaging tasks with occlusion heatmaps; research demo, not a medical device). Across **30 stratified splits** (WDBC, `n=569`; no external validation), calibrated logistic regression beat an MC-dropout residual MLP on mean Brier (**0.0199 vs. 0.0232**, selected **26/30**), and per-class conformal thresholds closed malignant under-coverage (**89.4% → 93.0%** at 92% target). | [Code](https://github.com/abdullahsattorovv/radiolens) · [Live Demo](https://abdullahsattorovv.github.io/radiolens/) |
| **ai-handwriting-calculator** | 27,952-parameter CNN trained from scratch in NumPy with browser inference, Python/JS parity tests, and uncertainty-based abstention. Achieves **98.61%** accuracy (**0.0023 ECE**) on 10,000 MNIST test digits; synthetic-operator caveats documented in model card. | [Code](https://github.com/abdullahsattorovv/ai-handwriting-calculator) · [Live Demo](https://abdullahsattorovv.github.io/ai-handwriting-calculator/) · [Model Card](https://github.com/abdullahsattorovv/ai-handwriting-calculator/blob/main/MODEL_CARD.md) |

### Interpretability, Reinforcement Learning & Sequential Agents

| Project | Summary & Verified Findings | Links |
| --- | --- | --- |
| **gradient-lab** | Seven-module interactive AI course & from-scratch NumPy/JS experiments verified via finite-difference gradient checks and CI parity tests. Includes a 2-layer transformer induction-head ablation study across 3 seeds (ablating Head `0.0`: **100% → 32.3–33.7%**; ablating both layer-1 heads: **4.6–5.1%**) and digit shift augmentation (**46.0% → 96.6%** under 1 px shift). *(Forked from `EssentialMath` as a theory reference.)* | [Code](https://github.com/abdullahsattorovv/gradient-lab) · [Live Demo](https://abdullahsattorovv.github.io/gradient-lab/) · [Study](https://github.com/abdullahsattorovv/gradient-lab/blob/master/experiments/INDUCTION.md) |
| **alphazero-tictactoe** | Self-play policy-value network + MCTS in NumPy & JS, evaluated exhaustively against an exact solver across all **4,520 decision states** (3 seeds). Reaches **99.4%** optimal moves at 100 simulations (vs. **97.0%** untrained + search), with training boosting low-budget 10-simulation play from **86.0% to 98.7%** (seed 0). | [Code](https://github.com/abdullahsattorovv/alphazero-tictactoe) · [Live Demo](https://abdullahsattorovv.github.io/alphazero-tictactoe/) · [Model Card](https://github.com/abdullahsattorovv/alphazero-tictactoe/blob/main/MODEL_CARD.md) |
| **neuroevolution-lab** | Controlled generalization comparison of NEAT neuroevolution vs. PPO under task shift. Randomizing pipe-gap difficulty during training raised `180 px` solve rate from **43–45% to 98–100%**, with evolution reaching **90%** in `25k` steps vs. **0%** for PPO. *(Credits Tech With Tim for core game/NEAT baseline.)* | [Code](https://github.com/abdullahsattorovv/neuroevolution-lab) · [Live Demo](https://abdullahsattorovv.github.io/neuroevolution-lab/) |
| **ai-driver** | Plain-JavaScript neuroevolution agent (`9 → 8 → 4`) achieving **99.0%** pass rate across **500 unseen 2D traffic layouts**. Sensor-fault study shows `0.05` noise cuts clean success from **98.0% to 36.6%**, while a 3-frame median filter recovers **92.8%** without retraining. *(Credits Radu Mariescu-Istodor for base driving/sensor framework.)* | [Code](https://github.com/abdullahsattorovv/ai-driver) · [Live Demo](https://abdullahsattorovv.github.io/ai-driver/) |
| **rps-opponent-modeling** | Zero-dependency online learning agent combining 15 context experts with an anti-exploitation random guard (`+0.775` vs. `+0.178` frequency baseline per round against win-stay/lose-shift across `100 × 300` trials). | [Code](https://github.com/abdullahsattorovv/rps-opponent-modeling) · [Live Demo](https://abdullahsattorovv.github.io/rps-opponent-modeling/) |

## Engineering Standards & Toolkit

- **Methodology:** start with simple baselines, validate across multiple seeds/splits without leakage, stress-test under distribution shift and sensor noise, and document limitations alongside results.
- **ML & Research:** Python · PyTorch · NumPy · scikit-learn · SciPy · Conformal Prediction · Calibration & Drift Evaluation
- **Serving & Web ML:** FastAPI · ONNX Runtime / ONNX Runtime Web · Docker · JavaScript (ES Modules) · React
- **Quality & CI:** `pytest` · Node Test Runner · GitHub Actions CI · Reproducible Seeded Benchmarks

> Interactive **MLP/Calibration Playground**, **BM25 Research Explorer**, and **Job-Description Matcher**: [abdullahsattorovv.github.io/portfolio](https://abdullahsattorovv.github.io/portfolio/)
