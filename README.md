# PNTraj: Prototype-Guided Radiomic Trajectory Learning for Pulmonary Nodules from Longitudinal CT



## 📚 Data Sources & Acknowledgments

This section describes the original data sources, annotation provenance, dataset partitioning, and usage conditions of the datasets employed in this study.

### 📊 Dataset Overview

| Dataset      | Original Imaging Source        | Annotations / Data Origin | Usage in This Study                   |
| :----------- | :----------------------------- | :------------------------ | :------------------------------------ |
| **NLSTLPN2** | NLST (TCIA)                    | NLSTLPN [2]               | Patient-level 5-fold cross-validation |
| **DMULPN**   | Original dataset providers [2] | Wang et al. [2]           | Independent external validation only  |

> **Important:** The original annotations and datasets are attributed to their respective providers. The use of these datasets in PNTraj does not imply ownership of the original data.

---

### 1. NLST: Original Imaging Data

The original CT imaging data underlying **NLSTLPN2**, including its source dataset **NLSTLPN**, were derived from the **National Lung Screening Trial (NLST)**, made available through **The Cancer Imaging Archive (TCIA)**.

We gratefully acknowledge the NLST Research Team for providing this valuable imaging resource to the research community.

**Citation Requirement**

Researchers using NLST-derived images, annotations, or data partitions associated with this study are kindly requested to cite the original NLST dataset [1] and comply with the applicable TCIA data usage policies.

> **[1] Original NLST Dataset**
>
> National Lung Screening Trial Research Team. (2013). *Data from the National Lung Screening Trial (NLST) [Data set].* The Cancer Imaging Archive.
>
> **DOI:** https://doi.org/10.7937/TCIA.HMQ8-J677

---

### 2. NLSTLPN2: Annotation Provenance & Cross-Validation

**NLSTLPN2** is derived from the **NLSTLPN** dataset introduced by Wang et al. (2026) [2].

The provenance and processing of NLSTLPN2 are summarized as follows:

* **Original CT images:** Sourced from NLST via TCIA [1].
* **Nodule annotations:** Inherited from the original NLSTLPN dataset [2].
* **Longitudinal correspondences:** Obtained from the original NLSTLPN annotations [2].
* **Data modification:** Original annotations are retained without modification.
* **Dataset partitioning:** A patient-level **5-fold cross-validation** split is performed.

The patient-level partitioning ensures that all CT examinations and longitudinal observations belonging to the same patient are assigned to the same fold, preventing patient-level data leakage across training and validation subsets.

**Attribution**

The original annotations and longitudinal dataset construction are credited to Wang et al. [2]. The contribution of this study is limited to reorganizing the existing data into reproducible patient-level cross-validation splits, without claiming ownership or authorship of the original annotations.

---

### 3. DMULPN: Private External Validation Dataset

**DMULPN** is a private dataset described in Wang et al. (2026) [2]. It was obtained through a request to the original authors and with their permission.

**Data Privacy & Ethical Compliance**

* **Patient anonymity:** The dataset was provided in a fully anonymized form and contains no information that could be used to identify individual patients.
* **Ethical compliance:** Data access and use were conducted in accordance with applicable ethical requirements, institutional policies, and data usage permissions.
* **Authorized access:** The dataset was obtained with permission from its original providers.

**Usage in This Study**

* **Purpose:** Exclusively used for independent external validation of PNTraj.
* **Partitioning:** No additional dataset repartitioning was performed.
* **Distribution:** The dataset is not publicly distributed through this repository.

> **Access Restriction**
>
> DMULPN remains subject to the access conditions and permissions established by its original providers. Researchers interested in obtaining or using DMULPN should consult the original publication [2] and contact the original authors to request the necessary authorization.

---

### 4. Data Usage & Redistribution Policy

All datasets referenced in this repository remain subject to their respective original licenses, data usage agreements, ethical requirements, and access restrictions.

The release of model implementations, experimental configurations, or cross-validation split information **does not grant permission to redistribute** original CT images, third-party annotations, restricted clinical information, or privately obtained datasets.

Researchers are responsible for obtaining the appropriate permissions from the original data providers before accessing, using, or redistributing any restricted materials.

---


### 📝 References & BibTeX

If you use the datasets, annotations, or data partitions described in this repository, please cite the corresponding original sources.

#### [1] National Lung Screening Trial (NLST)

**Original Dataset Citation**

```text
National Lung Screening Trial Research Team. (2013).
Data from the National Lung Screening Trial (NLST) [Data set].
The Cancer Imaging Archive.
https://doi.org/10.7937/TCIA.HMQ8-J677
```

<details>
<summary>📋 BibTeX — Click to expand</summary>

```bibtex
@misc{NLST2013,
  author       = {{National Lung Screening Trial Research Team}},
  title        = {Data from the National Lung Screening Trial (NLST)},
  year         = {2013},
  publisher    = {The Cancer Imaging Archive},
  doi          = {10.7937/TCIA.HMQ8-J677},
  url          = {https://doi.org/10.7937/TCIA.HMQ8-J677},
  note         = {Data set}
}
```

</details>

#### [2] LPNScreen: NLSTLPN & DMULPN

**Original Publication Citation**

```text
Wang M, Li X, Feng M and Li Y (2026).
LPNScreen: a longitudinal pulmonary nodule malignancy
risk prediction model based on temporal interval and
feature evolution modeling.
Frontiers in Medicine, 13:2011576.
https://doi.org/10.3389/fmed.2026.2011576
```

<details>
<summary>📋 BibTeX — Click to expand</summary>

```bibtex
@article{Wang2026LPNScreen,
  author  = {Wang, Mingyu and Li, Xiangrui and
             Feng, Min and Li, Yanxia},
  title   = {{LPNScreen}: A Longitudinal Pulmonary Nodule
             Malignancy Risk Prediction Model Based on
             Temporal Interval and Feature Evolution Modeling},
  journal = {Frontiers in Medicine},
  volume  = {13},
  pages   = {2011576},
  year    = {2026},
  doi     = {10.3389/fmed.2026.2011576},
  url     = {https://doi.org/10.3389/fmed.2026.2011576}
}
```

</details>

---

> **📌 Citation Notice**
>
> - **NLST-derived data:** Please cite the original NLST dataset [1].
> - **NLSTLPN / NLSTLPN2:** Please cite both the original NLST dataset [1] and the LPNScreen publication [2].
> - **DMULPN:** Please cite the LPNScreen publication [2] and obtain the necessary permissions from the original dataset providers.
>
> The release of this repository does not alter the citation requirements, ownership, or access restrictions of the original datasets.
