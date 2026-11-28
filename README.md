# Deep transfer learning enabled online state-of-health estimation of lithium-ion batteries under small samples across different cathode materials, ambient temperature and charge-discharge protocols

*Xiaopeng Li, Minghang Zhao\*, Shisheng Zhong, Junfu Li, Zhiquan Cui, Song Fu, Zhiqi Yan*  
*Harbin Institute of Technology and Civil Aviation University of China*

[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.jpowsour.2025.237503-blue)](https://doi.org/10.1016/j.jpowsour.2025.237503)
[![Free PDF](https://img.shields.io/badge/PDF-Accepted_Manuscript-brightgreen)](https://zhao62.github.io/SDTL-Battery-SOH/SDTL-Battery-SOH-Transfer-Learning-Li-2025.pdf)
[![Project Page](https://img.shields.io/badge/Website-Project_Page-informational)](https://zhao62.github.io/SDTL-Battery-SOH/)
[![Journal](https://img.shields.io/badge/Journal_of_Power_Sources_(Elsevier)-2025-orange)](https://doi.org/10.1016/j.jpowsour.2025.237503)

---

### 📄 Free Full-Text Access (Open-Access Accepted Manuscript)

* **Download Free PDF:** **[SDTL-Battery-SOH-Transfer-Learning-Li-2025.pdf](https://zhao62.github.io/SDTL-Battery-SOH/SDTL-Battery-SOH-Transfer-Learning-Li-2025.pdf)**
* **Publisher Version (Version of Record):** [ScienceDirect (Elsevier)](https://doi.org/10.1016/j.jpowsour.2025.237503)

> *Copyright & License Notice: This is the author's accepted manuscript of an article published in Journal of Power Sources, Vol. 650, 237503 (2025), available online at https://doi.org/10.1016/j.jpowsour.2025.237503. Shared for non-commercial personal academic access under a [CC BY-NC-ND](https://creativecommons.org/licenses/by-nc-nd/4.0/) license.*

> **Code & Data Availability Statement:** Source code and proprietary laboratory NCM aging datasets are not publicly hosted in this repository. Public validation subsets from the NASA Prognostics Center of Excellence (NCA cells) are detailed in the manuscript. This page provides the freely accessible Accepted Manuscript and methodological overview for academic reference.

---

## 🔍 Research Problem: Small-Sample Cold Start Under Harsh Operating Regimes

Online **State-of-Health (SOH)** estimation is critical for safe **Battery Management Systems (BMS)**, yet real-world deployment faces severe domain shifts and data scarcity:
* **Cross-Material & Protocol Shifts:** Differences in cathode chemistries (**NCM vs. NCA**), charge–discharge rates (`1C`/`2C`), and ambient temperatures (such as **`4°C` low-temperature** environments with heightened polarization and internal resistance) substantially alter battery degradation trajectories.
* **Insufficient Early-Stage Target Data:** Collecting full-lifecycle aging data for every new cell or operating profile is impractical; models must adapt rapidly using only limited early-cycle measurements.

<p align="center">
  <img src="fig1.png" alt="Fig. 1. Deep transfer learning enabled online SOH estimation framework" width="85%">
</p>
<p align="center">
  <em>Fig. 1. Overview of the Self-attention-based Deep Transfer Learning (SDTL) framework for online SOH estimation across cathode materials and operating conditions.</em>
</p>

---

## 🧠 Methodology Overview (SDTL)

1. **Multi-Source Health Indicator Extraction & PCC Selection:** From high-frequency mid-SOC intervals (`3.8–4.2 V` charge and `3.8–3.4 V` discharge), 18 statistical, electrochemical, and dynamic health indicators (HIs) are extracted across voltage, current, and incremental capacity (IC) curves, and the most strongly correlated HIs are selected via Pearson Correlation Coefficient (PCC).
2. **Self-Attention Feature Representation:** A multi-head self-attention backbone with sinusoidal positional encoding captures global temporal degradation dependencies across sliding-window sequences without sequential recurrent bottlenecks.

<p align="center">
  <img src="fig5.png" alt="Fig. 5. Structure of self-attention-based model" width="85%">
</p>
<p align="center">
  <em>Fig. 5. Architecture of the self-attention-based feature learning model.</em>
</p>

3. **Lightweight Last-Layer Fine-Tuning Transfer:** Pre-trained on historical source-domain aging data, the model freezes lower generic representation layers and fine-tunes only the final fully connected layer using a small fraction of early-stage target-battery data, preventing overfitting while minimizing online adaptation overhead.

---

## 🌐 Key Findings & Cross-Disciplinary Relevance

Evaluated across laboratory **NCM** full-lifecycle tests (`1C`/`2C`) and public **NASA NCA** battery datasets spanning distinct discharge rates and ambient temperatures (`24°C` and `4°C`):

Qualitative Takeaways (see full paper for detailed experiments & error analyses):
* **Effective Small-Sample Adaptation:** Fine-tuning only the final output layer with limited early-cycle target data enables stable full-life SOH tracking and accurate End-of-Life (EOL) awareness without retraining from scratch.
* **Resilience Under Low Temperature & High Discharge Rates:** Under challenging `4°C` low-temperature and `2C` high-rate regimes where electrochemical nonlinearity intensifies, selected dynamic HIs combined with transferred self-attention representations preserve smooth degradation tracking.
* **Consistency Across Random Splits:** Repeated multi-trial evaluations show tight error variance and strong robustness against data-partitioning randomness—essential for reliable BMS deployment.

**Cross-Disciplinary Applicability:**  
This **"Multi-Source Feature Selection → Self-Attention Pre-Training → Lightweight Last-Layer Fine-Tuning"** paradigm is broadly applicable to **electric-vehicle battery packs, grid energy storage, aerospace power systems, and small-sample Prognostics and Health Management (PHM)** under variable environments.

---

## 🔗 Related Work in Our Group (Battery BMS & PHM)

* **BMSFormer (Energy, 2024):** *BMSFormer: An efficient deep learning model for online state-of-health estimation of lithium-ion batteries under high-frequency early SOC data with strong correlated single health indicator* — [Project Page & Free PDF](https://zhao62.github.io/BMSFormer/)
* **TSRF (Measurement, 2025):** *Thermodynamic Simulation-assisted Random Forest: Towards explainable fault diagnosis of combustion chamber components of marine diesel engines* — [Project Page & Free PDF](https://zhao62.github.io/Thermodynamic-Simulation-Assisted-Random-Forest/)
* **CAAN (Ships and Offshore Structures, 2026):** *Control-aware affine network: a novel framework for reliable fault diagnosis of marine diesel engines in dynamic maneuvers* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Affine-Network/)
* **CA-DANN (Transactions of the Institute of Measurement and Control, 2026):** *Fault diagnosis of marine diesel engine via control-aware domain adversarial network: A control-diagnosis collaboration perspective* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Domain-Adversarial-Network/)

---

## 📝 Citation

If you find this framework or paper helpful for your research, please consider citing:

```bibtex
@article{li2025sdtl,
  title={Deep transfer learning enabled online state-of-health estimation of lithium-ion batteries under small samples across different cathode materials, ambient temperature and charge-discharge protocols},
  author={Li, Xiaopeng and Zhao, Minghang and Zhong, Shisheng and Li, Junfu and Cui, Zhiquan and Fu, Song and Yan, Zhiqi},
  journal={Journal of Power Sources},
  volume={650},
  pages={237503},
  year={2025},
  publisher={Elsevier},
  doi={10.1016/j.jpowsour.2025.237503}
}
```

---

## 📬 Contact

For academic inquiries or collaboration requests, please contact the corresponding author:  
**Minghang Zhao** (`zhaomh@hit.edu.cn`), Harbin Institute of Technology.

---

**Topics:** `Battery SOH Estimation` · `Deep Transfer Learning` · `Self-Attention` · `Lithium-Ion Battery` · `Small-Sample Learning` · `BMS` · `Low Temperature` · `PHM`
