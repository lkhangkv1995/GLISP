# Glioma Image-Level and Slide-Level Gene Predictor (GLISP)

GLISP is an open-source AI framework designed to advance the molecular diagnosis of adult diffuse glioma using whole-slide histopathology images. Incorporating multiple-instance learning, GLISP enables the prediction of key genetic events from standard hematoxylin and eosin (H&E) sections, streamlining and augmenting molecular testing in neuro-oncology.

![GLISP AI Framework Overview](logo/logo.jpg "GLISP AI Framework")


## Key Features

- Automated prediction of nine major glioma genetic alterations:
  - **IDH1/2**, **ATRX**, **TP53** mutations
  - **TERT** promoter mutations
  - **CDKN2A/B** homozygous deletion (CHD)
  - **EGFR** amplification (EGFRamp)
  - 7 gain/10 loss (7+/10-)
  - 1p/19q co-deletion
  - **MGMT** promoter methylation
- Two-stage model design:
  - **GLISP-P:** patch-level gene prediction
  - **GLISP-W:** slide/patient-level aggregation for clinical decision support
- Trained on The Cancer Genome Atlas (TCGA) whole-slide images, externally validated on slides from Tokyo Women’s Medical University.

## Performance Highlights

- **IDH1/2** and **1p/19q** co-deletion prediction achieved high performance:
  - Internal cross-validation AUCs: 0.75/0.79 and 0.73/0.80 (patch/case, respectively)
  - External validation AUCs: 0.76/0.83 and 0.78/0.88
- Outperformed average human pathologist accuracy in major molecular-based diagnostic categories.

## Why GLISP?

GLISP bridges histopathology and genomics, delivering interpretable, deployable AI to assist in integrated WHO 2021 classifications of adult gliomas. This tool is meant for both research and translational applications in computational pathology.

---

## Getting Started

Detailed instructions on installation, data preparation, and usage will be provided here.

## Citation

If you use GLISP in your research, please cite:

> [https://www.mdpi.com/2306-5354/12/1/12]

---

For any questions, contributions, or issues, please open an issue or contact the repository maintainer.
