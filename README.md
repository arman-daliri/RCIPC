# RCIPC

### Modeling Rumination and Causal Interpretations of its Psychological Correlates via Regularized Regression, XAI, and PCMCI


![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Machine
Learning](https://img.shields.io/badge/Machine_Learning-FF6F00?style=for-the-badge)
![Explainable
AI](https://img.shields.io/badge/Explainable_AI-8E44AD?style=for-the-badge)
![Causal
Discovery](https://img.shields.io/badge/Causal_Discovery-16A085?style=for-the-badge)

![LASSO](https://img.shields.io/badge/LASSO-blue?style=flat-square)
![Elastic
Net](https://img.shields.io/badge/Elastic_Net-blue?style=flat-square)
![Ridge](https://img.shields.io/badge/Ridge-blue?style=flat-square)
![GraphNet](https://img.shields.io/badge/GraphNet-blue?style=flat-square)
![SHAP](https://img.shields.io/badge/SHAP-orange?style=flat-square)
![LIME](https://img.shields.io/badge/LIME-green?style=flat-square)
![PCMCI](https://img.shields.io/badge/PCMCI-purple?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

------------------------------------------------------------------------

## Overview

RCIPC is a machine learning framework for modeling rumination and
investigating its psychological correlates through regularized
regression, Explainable Artificial Intelligence (XAI), and causal
discovery.

The project uses Ecological Momentary Assessment (EMA) data to explore
relationships between rumination and momentary psychological states.

## Methodology

1.  **Preprocessing:** Data validation, individual-level normalization,
    and temporal detrending.
2.  **Predictive Modeling:** LASSO, Elastic Net, Ridge, and GraphNet
    regression.
3.  **Explainability:** Feature interpretation using LIME and SHAP.
4.  **Causal Discovery:** Investigating conditional dependencies using
    PCMCI.

## Dataset

  Characteristic        Description
  --------------------- --------------------------------------
  Participants          95
  Duration              21 days
  Assessments per day   6
  Valid observations    9,833
  Target variable       Rumination (Brooding and Reflection)

## Results

LASSO achieved the best overall predictive performance.

  Model                RMSE          R²   Pearson's r
  ------------- ----------- ----------- -------------
  **LASSO**       **6.180**   **0.613**     **0.783**
  Elastic Net         6.181       0.612         0.783
  Ridge               6.184       0.612         0.782
  GraphNet            6.200       0.610         0.781

**Key Findings:** - Depressed mood, tension, and awareness were among
the most important predictive features. - Anger showed a strong positive
association with rumination. - Happiness and satisfaction showed strong
negative associations. - PCMCI identified significant contemporaneous
associations with all 15 other psychological variables.

## Repository Structure

``` text
RCIPC/
├── data/
├── outputs/
├── final_models_per_day.ipynb
├── LICENSE
└── README.md
```

## Getting Started

``` bash
git clone https://github.com/arman-daliri/RCIPC.git
cd RCIPC
pip install notebook
jupyter notebook
```

Open `final_models_per_day.ipynb` to explore the experiments.

## Research Paper

**Modeling Rumination and Causal Interpretations of its Psychological
Correlates via Regularized Regression, XAI, and PCMCI**

**Authors:** - Zahra Chizari - Nora Mahdavi - Pegah Saadat Salmani -
Arman Daliri

## Citation

``` text
Chizari, Z., Mahdavi, N., Saadat Salmani, P., & Daliri, A.
Modeling Rumination and Causal Interpretations of its
Psychological Correlates via Regularized Regression,
XAI, and PCMCI.
```

## Contact

-   **Zahra Chizari:** Zahra.Chizari@ce.sharif.edu
-   **Nora Mahdavi:** Nora.mahdavi@iau.ir
-   **Arman Daliri:** A.Daliri@iau.ac.ir

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE)
for details.
