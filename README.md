# Abdullah Sattorov

**Machine Learning Engineer · Applied AI Research**

Machine Learning Engineer at **verido.ai** and BSc student in Artificial Intelligence, based in Khujand, Tajikistan.

I build and evaluate machine learning systems with an emphasis on **reliability and generalization**: model calibration, uncertainty estimation, dataset shift, and robustness. My work combines empirical research, reproducible experiments, and practical demos and services.

## Research and engineering interests

- **Reliable ML:** calibration, uncertainty estimation, dataset-shift detection, and label-free performance estimation.
- **Evaluation:** reproducible benchmarks, repeated-split experiments, subgroup analysis, and decision-curve analysis.
- **Computer vision:** OCR, visual prompting, frozen-model adaptation, and ONNX-based inference.
- **Learning and optimization:** PPO, neuroevolution, and generalization under changing environments.

## Selected projects

| Project | Focus and evidence |
| --- | --- |
| [shiftwatch](https://github.com/abdullahsattorovv/shiftwatch) | Dataset-shift detection and label-free accuracy estimation. Benchmarks PSI, KS, MMD, classifier two-sample tests, average confidence, and ATC. The experiments document detector failure modes, including false alarms from the conventional PSI threshold on no-shift trials. |
| [radiolens](https://github.com/abdullahsattorovv/radiolens) | Calibration and clinical-risk benchmark, plus an in-browser chest X-ray visualization demo. On the Wisconsin Diagnostic Breast Cancer dataset (569 samples; 30 stratified splits), logistic regression achieved a Brier score of 0.0199 and AUROC of 0.9961. The project reports limitations, including no external validation; the demo is not a medical device. |
| [neuroevolution-lab](https://github.com/abdullahsattorovv/neuroevolution-lab) | Experimental comparison of neuroevolution and PPO under environment changes. Randomizing task difficulty during training increased the reported solve rate from 43–45% to 98–100% at a 180 px gap. |
| [ai-driver](https://github.com/abdullahsattorovv/ai-driver) | Neuroevolution-based 2D driving simulation with sensor-fault experiments. In the documented noisy-sensor evaluation, a three-frame median filter raised success from 36.6% to 92.8% without retraining. |

## Publication

Co-author of [Whispering to a Blackbox: Bootstrapping Frozen OCR with Visual Prompts](https://arxiv.org/abs/2603.05276), arXiv (2026).

## Technical toolkit

**Python** · **PyTorch** · **scikit-learn** · **FastAPI** · **ONNX Runtime** · **JavaScript** · **Docker**

## Links

[Portfolio](https://abdullahsattorovv.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/abdullah-s-97ba17285)
