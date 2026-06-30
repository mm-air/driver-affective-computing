<div align="center">

# 🚗 Awesome Driver Facial Expressions

### Papers and datasets for driver behavior, facial macro-expressions, and micro-expressions

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Datasets](https://img.shields.io/badge/datasets-28-0969da)](#-dataset-map)
[![Papers](https://img.shields.io/badge/papers-28-6f42c1)](#-papers)
[![Tables](https://img.shields.io/badge/source_tables-I–III-1a7f37)](#-dataset-map)
[![Updated](https://img.shields.io/badge/access_checked-2026--06--30-555)](#-access-legend)

<p>
  A curated map of the resources reviewed in Tables I–III of
  <em>Exploring Spontaneous Facial Micro-Expressions in On-Road Driver Behavior</em>.
</p>

[Dataset map](#-dataset-map) · [Papers](#-papers) · [Choose a dataset](#-choose-a-dataset) · [Machine-readable CSV](data/datasets.csv)

</div>

---

## Contents

- [Why this list](#-why-this-list)
- [Dataset map](#-dataset-map)
  - [Driver facial behavior](#table-i--driver-facial-behavior)
  - [Driver facial macro-expressions](#table-ii--driver-facial-macro-expressions)
  - [Facial micro-expressions](#table-iii--facial-micro-expressions)
- [Papers](#-papers)
- [Choose a dataset](#-choose-a-dataset)
- [Terminology](#-terminology)
- [Source and curation notes](#-source-and-curation-notes)

## 💡 Why this list

Driver-facing vision datasets are not interchangeable. Head pose and activity
datasets are useful for attention and distraction; facial macro-expression
datasets target observable emotion; facial micro-expression datasets capture
brief, subtle movements—but almost all established FME benchmarks were recorded
outside driving.

```text
Driver monitoring
├── Facial behavior         → head pose · yawning · distraction · activity
├── Macro-expressions       → visible, sustained driver emotion
└── Micro-expressions       → brief, involuntary affective leakage
```

## 🗺️ Dataset map

### Access legend

- 🟢 **Open** — a current official download or public repository was verified.
- 🟡 **Limited** — registration, agreement, request, or research-only terms apply.
- ⚪ **Paper** — the publication is linked; no current official download was verified.
- 🔴 **Unavailable** — the source paper explicitly reports the dataset as non-public.

Access is intentionally shown separately from the historical table values. Links
and conditions change; always read the host’s current license.

### Table I · Driver facial behavior

Primarily head pose, fatigue, drowsiness, distraction, and driver activity—not
facial-expression datasets.

| Dataset | Subjects | Size | Format | Resolution | Environment | Application | Access |
|---|---:|---:|---|---|---|---|---|
| [DriveAHead](https://openaccess.thecvf.com/content_cvpr_2017_workshops/w13/html/Schwarz_DriveAHead_-_A_CVPR_2017_paper.html) | 20 | 1M images | RGB, depth, IR | 512 × 424 | Car | Pose estimation | 🟢 Open |
| [DD-Pose](https://dd-pose-dataset.tudelft.nl/eval/overview/home) | 27 | 330K images | RGB | 2048 × 2048 | Car | Pose estimation | 🟢 Open |
| [DrivFace](https://archive.ics.uci.edu/dataset/378/drivface) | 4 | 606 images | RGB | 640 × 480 | Car | Pose estimation | 🟢 Open |
| [YawDD](https://doi.org/10.21227/E1QM-HB90) | 107 | 351 clips | RGB | 640 × 480 | Car | Yawn detection | 🟢 Open |
| [YawDDR](https://doi.org/10.1109/TMM.2019.2937769) | 107 | 486 clips | RGB | 640 × 480 | Car | Yawn detection | ⚪ Paper |
| [AUCDD](https://doi.org/10.1155/2019/4125865) | 44 | 14,478 images | RGB | 1080 × 1920; 640 × 480 | Car | Activity detection | ⚪ Paper |
| [Drive&Act](https://driveandact.com/) | 15 | 9.6M images | RGB, depth, IR | 1280 × 1024 | Car | Activity detection | 🟡 Research-only |
| [DMD](https://github.com/Vicomtech/DMD-Driver-Monitoring-Dataset) | 37 | 41 h video | RGB, depth, IR | 1920 × 1080; 1280 × 720 | Car, simulator | Activity detection | 🟢 Open¹ |
| [DAD](https://www.ce.cit.tum.de/en/mmk/dad/) | 31 | 386 clips | Depth, IR | 224 × 171 | Car, simulator | Activity detection | 🟡 Research-only |

> ¹ DMD’s original table entry describes RGB, depth, and IR across real and
> simulated driving. Its current repository states that the 2026 release retains
> only real-car RGB material for 14 unrestricted subjects.

### Table II · Driver facial macro-expressions

FMaE datasets for driver emotion analysis. The asterisk on KMU-FED reproduces
the paper’s note that its expressions may be posed.

| Dataset | Subjects | Size | Format | Resolution | Environment | Expression | Access |
|---|---:|---:|---|---|---|---|---|
| [KMU-FED](https://cvpr.kmu.ac.kr/KMU-FED.htm) | 12 | 55 clips | IR | 1600 × 1200 | Car | Posed* | 🟡 Request |
| [On-road DFE](https://doi.org/10.3390/app12020807) | 25 | 69,923 images | RGB | 3840 × 1080 | Car | Spontaneous | 🔴 Unavailable |
| [DEFE](https://arxiv.org/abs/2005.08626) | 60 | 164 clips | RGB | 1920 × 1080; 640 × 480 | Simulator | Spontaneous | ⚪ Paper |
| [DEFE+](https://doi.org/10.1109/TCSS.2021.3127935) | 40 | 240 clips | RGB | 640 × 480 | Simulator | Spontaneous | ⚪ Paper |
| [PPB-Emo](https://doi.org/10.6084/m9.figshare.c.5744171.v1) | 40 | 240 clips | RGB | 1920 × 1080; 1080 × 720 | Simulator | Spontaneous | 🟢 Open |
| [MDCS](https://doi.org/10.3390/s22124402) | 4 | 112 h | RGB, IR | 1280 × 720 | Car | Spontaneous | ⚪ Paper/code |
| [AIDE](https://github.com/ydk122024/AIDE) | — | 521.64K images | RGB | 1920 × 1080 | Car | Spontaneous | 🟡 Non-commercial |

### Table III · Facial micro-expressions

General FME benchmarks. At the time of the review, none was a driver dataset.

| Dataset | Subjects | Size | Format | Resolution | Environment | Access |
|---|---:|---:|---|---|---|---|
| [SAMM](https://doi.org/10.1109/TAFFC.2016.2573832) | 32 | 159 clips | Grayscale | 2040 × 1088 | Lab | 🟡 Request |
| [SAMM-LV](https://arxiv.org/abs/1911.01519) | 32 | 79 clips | Grayscale | 2040 × 1088 | Lab | 🟡 Request |
| [SMIC-HS](https://doi.org/10.1109/FG.2013.6553717) | 16 | 164 clips | RGB | 640 × 480 | Lab | 🟡 Agreement |
| [SMIC-E-Long](https://doi.org/10.1016/j.neucom.2021.02.022) | 26 | 162 clips | RGB | 640 × 480 | Lab | ⚪ Paper |
| [CASME](https://melabipcas.github.io/melab/en/databases.html) | 19 | 195 clips | RGB | 640 × 480; 1280 × 720 | Lab | 🟡 Application |
| [CASME II](https://melabipcas.github.io/melab/en/databases.html) | 26 | 247 clips | RGB | 640 × 480 | Lab | 🟡 Application |
| [CAS(ME)²](https://melabipcas.github.io/melab/en/databases.html) | 22 | 57 clips | RGB | 640 × 480 | Lab | 🟡 Application |
| [CAS(ME)³](https://doi.org/10.1109/TPAMI.2022.3174895) | 247 | 1,109 clips | RGB, depth, physiological, voice | 1280 × 720 | Lab | ⚪ Paper |
| [MEVIEW](https://cmp.felk.cvut.cz/~cechj/ME/) | 16 | 31 clips | RGB | 720 × 1280 | Wild | ⚪ Paper |
| [MMEW](https://doi.org/10.1109/TPAMI.2021.3067464) | 36 | 300 clips | RGB | 1920 × 1080 | Lab | 🟡 Request |
| [4DME](https://doi.org/10.1109/TAFFC.2022.3182342) | 56 | 1,068 clips | RGB, depth, grayscale, 3D mesh | 1200 × 1600; 640 × 480 | Lab | 🟡 Request |
| [DFME](https://mea-lab-421.github.io/) | 671 | 7,526 clips | RGB, depth | 1024 × 768 | Lab | 🟡 Application |

## 📚 Papers

### Driver facial behavior

- **DriveAHead — A Large-Scale Driver Head Pose Dataset** · Schwarz et al.,
  CVPR Workshops 2017 · [Paper](https://openaccess.thecvf.com/content_cvpr_2017_workshops/w13/html/Schwarz_DriveAHead_-_A_CVPR_2017_paper.html)
- **DD-Pose — A Large-Scale Driver Head Pose Benchmark** · Roth & Gavrila,
  IEEE IV 2019 · [Paper](https://intelligent-vehicles.org/wp-content/uploads/2019/05/roth2019iv_driver_observation_dataset.pdf)
- **A Reduced Feature Set for Driver Head Pose Estimation** · Diaz-Chito et al.,
  Applied Soft Computing 2016 · [DOI](https://doi.org/10.1016/j.asoc.2016.04.027)
- **YawDD: A Yawning Detection Dataset** · Abtahi et al., ACM MMSys 2014 ·
  [DOI](https://doi.org/10.1145/2557642.2563678)
- **Driver Yawning Detection Based on Subtle Facial Action Recognition** ·
  Yang et al., IEEE Transactions on Multimedia 2021 ·
  [DOI](https://doi.org/10.1109/TMM.2019.2937769)
- **Driver Distraction Identification with an Ensemble of CNNs** · Eraqi et al.,
  Journal of Advanced Transportation 2019 ·
  [DOI](https://doi.org/10.1155/2019/4125865)
- **Drive&Act: A Multi-Modal Dataset for Fine-Grained Driver Behavior
  Recognition in Autonomous Vehicles** · Martin et al., ICCV 2019 ·
  [Paper](https://openaccess.thecvf.com/content_ICCV_2019/html/Martin_DriveAct_A_Multi-Modal_Dataset_for_Fine-Grained_Driver_Behavior_Recognition_in_ICCV_2019_paper.html)
- **DMD: A Large-Scale Multi-Modal Driver Monitoring Dataset for Attention and
  Alertness Analysis** · Ortega et al., ECCV 2020 ·
  [DOI](https://doi.org/10.1007/978-3-030-58536-5_23)
- **Driver Anomaly Detection: A Dataset and Contrastive Learning Approach** ·
  Köpüklü et al., WACV 2021 ·
  [Paper](https://openaccess.thecvf.com/content/WACV2021/html/Kopuklu_Driver_Anomaly_Detection_A_Dataset_and_Contrastive_Learning_Approach_WACV_2021_paper.html)

### Driver facial macro-expressions

- **Driver’s Facial Expression Recognition in Real-Time for Safe Driving** ·
  Jeong & Ko, Sensors 2018 · [DOI](https://doi.org/10.3390/s18124270)
- **On-Road Driver Emotion Recognition Using Facial Expression** · Xiao et al.,
  Applied Sciences 2022 · [DOI](https://doi.org/10.3390/app12020807)
- **A Spontaneous Driver Emotion Facial Expression Dataset for Intelligent
  Vehicles** · Li et al., IEEE TAC 2023 ·
  [Preprint](https://arxiv.org/abs/2005.08626)
- **CogEmoNet: A Cognitive-Feature-Augmented Driver Emotion Recognition Model
  for Smart Cockpit** · Li et al., IEEE TCSS 2022 ·
  [DOI](https://doi.org/10.1109/TCSS.2021.3127935)
- **A Multimodal Psychological, Physiological and Behavioural Dataset for Human
  Emotions in Driving Tasks** · Li et al., Scientific Data 2022 ·
  [DOI](https://doi.org/10.1038/s41597-022-01557-2)
- **Multimodal Data Collection System for Driver Emotion Recognition Based on
  Self-Reporting in Real-World Driving** · Oh et al., Sensors 2022 ·
  [DOI](https://doi.org/10.3390/s22124402)
- **AIDE: A Vision-Driven Multi-View, Multi-Modal, Multi-Tasking Dataset for
  Assistive Driving Perception** · Yang et al., ICCV 2023 ·
  [Paper](https://openaccess.thecvf.com/content/ICCV2023/html/Yang_AIDE_A_Vision-Driven_Multi-View_Multi-Modal_Multi-Tasking_Dataset_for_Assistive_Driving_ICCV_2023_paper.html)

### Facial micro-expressions

- **SAMM: A Spontaneous Micro-Facial Movement Dataset** · Davison et al.,
  IEEE TAC 2018 · [DOI](https://doi.org/10.1109/TAFFC.2016.2573832)
- **SAMM Long Videos: A Spontaneous Facial Micro- and Macro-Expressions
  Dataset** · Yap et al., FG 2020 · [Preprint](https://arxiv.org/abs/1911.01519)
- **A Spontaneous Micro-Expression Database: Inducement, Collection and
  Baseline** · Li et al., FG 2013 ·
  [DOI](https://doi.org/10.1109/FG.2013.6553717)
- **Micro-Expression Spotting: A New Benchmark** · Tran et al.,
  Neurocomputing 2021 · [DOI](https://doi.org/10.1016/j.neucom.2021.02.022)
- **CASME Database: A Dataset of Spontaneous Micro-Expressions Collected from
  Neutralized Faces** · Yan et al., FG 2013 ·
  [DOI](https://doi.org/10.1109/FG.2013.6553799)
- **CASME II: An Improved Spontaneous Micro-Expression Database and the
  Baseline Evaluation** · Yan et al., PLOS ONE 2014 ·
  [DOI](https://doi.org/10.1371/journal.pone.0086041)
- **CAS(ME)²: A Database for Spontaneous Macro-Expression and Micro-Expression
  Spotting and Recognition** · Qu et al., IEEE TAC 2018 ·
  [DOI](https://doi.org/10.1109/TAFFC.2017.2654440)
- **CAS(ME)³: A Third Generation Facial Spontaneous Micro-Expression Database
  with Depth Information and High Ecological Validity** · Li et al.,
  IEEE TPAMI 2023 · [DOI](https://doi.org/10.1109/TPAMI.2022.3174895)
- **Spotting Facial Micro-Expressions “In the Wild”** · Husák et al.,
  CVWW 2017 · [Paper](https://cmp.felk.cvut.cz/~cechj/ME/)
- **Video-Based Facial Micro-Expression Analysis: A Survey of Datasets,
  Features and Algorithms** · Ben et al., IEEE TPAMI 2022 ·
  [DOI](https://doi.org/10.1109/TPAMI.2021.3067464)
- **4DME: A Spontaneous 4D Micro-Expression Dataset with Multimodalities** ·
  Li et al., IEEE TAC 2023 · [DOI](https://doi.org/10.1109/TAFFC.2022.3182342)
- **DFME: A New Benchmark for Dynamic Facial Micro-Expression Recognition** ·
  Zhao et al., IEEE TAC 2024 · [Preprint](https://arxiv.org/abs/2301.00985)

## 🧭 Choose a dataset

| Goal | Strong starting points | Why |
|---|---|---|
| Driver head-pose estimation | DD-Pose, DriveAHead | Naturalistic driving and pose ground truth |
| Driver activity recognition | Drive&Act, DMD, AIDE | Multiview and multimodal driver behavior |
| Driver emotion recognition | PPB-Emo, AIDE, KMU-FED | Driver-specific affect labels |
| FME recognition baseline | SAMM, CASME II, SMIC-HS | Widely used, high-speed benchmarks |
| FME spotting in long video | SAMM-LV, CAS(ME)² | Long sequences with macro/micro events |
| Multimodal FME research | CAS(ME)³, 4DME | Depth, physiology, voice, and 3D geometry |
| Large-scale deep learning | DFME | 7,526 clips from 671 participants |
| Domain generalization to driving | General FME + driver datasets | No legacy Table III benchmark is driver-specific |

## 📖 Terminology

| Term | Meaning |
|---|---|
| **FE** | Facial expression |
| **FMaE** | Facial macro-expression: visible and relatively sustained |
| **FME / ME** | Facial micro-expression: brief, subtle, and often involuntary |
| **FACS** | Facial Action Coding System |
| **AU** | Action Unit: an anatomically grounded facial movement |
| **RGB / IR / NIR** | Visible-light / infrared / near-infrared imagery |
| **Wild** | Uncontrolled, naturally occurring capture |

## 🔎 Source and curation notes

This list reproduces the values in Tables I–III of:

> Xinqi Fan, Chuin Hong Yap, Marleen De Weser, Hazem Abdelkawy, and Moi Hoon
> Yap. 2026. **Exploring Spontaneous Facial Micro-Expressions in On-Road Driver
> Behavior.** *IEEE Transactions on Affective Computing* 17(2), 1847–1859.
> [DOI](https://doi.org/10.1109/TAFFC.2026.3672547)

- Table values are transcribed as printed, including differences between values
  in the tables and fuller descriptions in the body text.
- Access labels were checked independently on 30 June 2026 and are not claims
  made by the source paper.
- A link to a publication is not a claim that its human-subject dataset is open.
- The source paper introduces RDFE, RDFME, and SDFME after the comparison
  tables; they are therefore outside the requested Tables I–III scope.

Machine-readable metadata lives in [`data/datasets.csv`](data/datasets.csv).
The source citation is available as [`CITATION.bib`](CITATION.bib).

---

<div align="center">
  <sub>Built for safer driver monitoring—and for fewer afternoons lost to broken dataset links.</sub>
</div>
