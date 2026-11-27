# Leakage-Aware Credit Card Fraud Detection

**Accepted at ICRPSET 2026** · Research paper and manuscript sources

> **A Leakage-Aware Two-Stage Framework for Temporal and Graph-Based Credit Card Fraud Detection**

**Moynul Islam Mahi · Mahfuzur Rahman Khan Fahad · Md. Jahidul Islam · Kamruddin Nur · Aminun Nahar**

Department of Computer Science, American International University-Bangladesh, Dhaka, Bangladesh

[**Read the paper (PDF)**](manuscript/paper.pdf) · [LaTeX source](manuscript/paper.tex) · [Citation](CITATION.cff)

## Conference

Accepted at the **2026 International Conference on Recent Progresses in Science, Engineering and Technology (ICRPSET)**, scheduled for **8–9 December 2026**, Faculty of Engineering, University of Rajshahi, Rajshahi, Bangladesh.

This repository hosts the accepted conference manuscript, LaTeX sources, and accompanying figures. The PDF is compiled from the author-supplied sources. Proceedings details, including a DOI and page range, are pending.

## Overview

Fraud detection must catch rare fraudulent transactions while keeping false alerts manageable. This work studies a two-stage cascade under a chronological evaluation protocol: a LightGBM filter screens transactions, and an XGBoost verifier processes the suspicious subset using causal tabular features, temporal representations, and customer–merchant graph embeddings.

The study examines both the benefits and costs of routing. It reports precision, recall, analyst workload, fraud lost at the first stage, matched baselines, ablations, and repeated-seed results.

## Framework

![Overview of the leakage-aware two-stage temporal and graph framework](manuscript/fig_framework.png)

1. **Chronological evaluation:** separate training, validation, and later-period test partitions; models and representations are fitted on training data, and thresholds are selected on validation data.
2. **Causal features:** 21 tabular features computed from transaction attributes and earlier history.
3. **Label-free representations:** a 16-dimensional Temporal Transformer embedding and 32 dimensions of customer–merchant graph embeddings.
4. **Two-stage routing:** LightGBM screens all transactions; XGBoost verifies a 69-dimensional feature vector for routed transactions. The verifier is trained on out-of-fold routed records.
5. **Interpretation and monitoring:** SHAP explanations, monthly performance, Population Stability Index, and retrospective ADWIN monitoring.

See Sections III–IV of the [paper](manuscript/paper.pdf) for the precise protocol, routing construction, and experimental settings.

## Reported results

The manuscript evaluates the Sparkov-based dataset on **555,719 test transactions**, including **2,145 fraud cases**. The values below are reported in the paper, rather than independently reproduced by this repository. Precision, recall, and F1 are mean ± standard deviation over five seeds.

| Configuration | Precision | Recall | F1 | Alerts / 1,000 | Routed to verifier |
| --- | --- | --- | --- | --- | --- |
| Two-stage cascade, Stage 1 recall target 0.90 | **0.980 ± 0.004** | 0.848 ± 0.006 | 0.909 ± 0.002 | **3.34** | 0.34% |
| Two-stage cascade, target 0.98 (sensitivity analysis) | 0.955 ± 0.014 | 0.905 ± 0.008 | 0.930 ± 0.003 | 3.66 | 0.81% |
| Single-stage XGBoost, all features | 0.946 ± 0.011 | 0.905 ± 0.007 | 0.925 ± 0.003 | 3.69 | — |

At the pre-specified 0.90 target, the cascade achieves the highest precision and fewest alerts among the compared models, while its first-stage filter removes about 15% of fraud before verification. The 0.98 target is a sensitivity analysis. The temporal embedding improves single-stage models; the graph embedding does not improve them in the reported ablations.

The benchmark is synthetic. Real transaction streams, institution-specific costs, entity-disjoint evaluation, latency, and adversarial robustness remain areas for further evaluation.

## Repository contents

```text
.
├── README.md
├── CITATION.cff                 # GitHub citation metadata
├── citation.bib                 # BibTeX citation with acceptance status
├── RIGHTS.md                   # Manuscript and third-party rights
└── manuscript/
    ├── paper.pdf               # Compiled manuscript
    ├── paper.tex               # Original LaTeX content, renamed for clarity
    ├── IEEEtran.cls            # Bundled document class
    ├── fig_*.png               # Five figures referenced by the manuscript
    └── clean_*.png             # Seven additional supplied figure assets
```

The original manuscript content and all supplied figures are preserved. **Experiment notebooks, training/inference code, model weights, and datasets are not included in the supplied folder.** This is a paper archive; it does not currently provide an executable reproduction of the experiments.

## Build the PDF

Install [Tectonic](https://tectonic-typesetting.github.io/) and run from the repository root:

```bash
cd manuscript
tectonic --untrusted paper.tex
```

The command produces `manuscript/paper.pdf`. Tectonic may download LaTeX packages on its first run. Alternatively, upload the contents of `manuscript/` to Overleaf and select `paper.tex` as the main document.

## Dataset

The paper uses the public [Credit Card Transactions Fraud Detection dataset by Kartik Shenoy on Kaggle](https://www.kaggle.com/datasets/kartik2112/fraud-detection), derived from Sparkov. Obtain data from the original provider and follow its applicable terms. Dataset files are not redistributed here.

## Citation

Until proceedings details are available, use this citation and retain the acceptance note:

```bibtex
@inproceedings{mahi2026leakageaware,
  author    = {Mahi, Moynul Islam and Fahad, Mahfuzur Rahman Khan and
               Islam, Md. Jahidul and Nur, Kamruddin and Nahar, Aminun},
  title     = {A Leakage-Aware Two-Stage Framework for Temporal and
               Graph-Based Credit Card Fraud Detection},
  booktitle = {2026 International Conference on Recent Progresses in
               Science, Engineering and Technology (ICRPSET)},
  year      = {2026},
  note      = {Accepted conference paper; proceedings details pending},
  url       = {https://github.com/jahidbappi/leakage-aware-credit-card-fraud-detection}
}
```

Machine-readable metadata is available in [CITATION.cff](CITATION.cff), with the same BibTeX entry in [citation.bib](citation.bib).

## Acknowledgment

The paper acknowledges the Ubiquitous, Cloud, and Human-Computer Interaction (UCH) Research Group, Department of Computer Science, American International University-Bangladesh, for supporting this research.

## Rights and contact

The manuscript retains its supplied copyright notice. No additional open-source or Creative Commons license is granted by this repository. `IEEEtran.cls` retains its own license notice; see [RIGHTS.md](RIGHTS.md).

For questions about the paper or repository, [open an issue](https://github.com/jahidbappi/leakage-aware-credit-card-fraud-detection/issues) or consult the author contact information in the manuscript.
