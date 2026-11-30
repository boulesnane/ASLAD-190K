<div align="center">

# ASLAD-190K

### Arabic Sign Language Alphabet Dataset — 190,000 Images

</div>

---

> **📌 If you use ASLAD-190K in your research, please cite our paper** (see [Citation](#-citation)).

<p align="center">
  <img src="https://cdn-uploads.huggingface.co/production/uploads/67a1139ee33ad447945afeaf/6JsJrkmPTTh1G7qwTu0DB.jpeg" alt="Sample images from the ASLAD-190K dataset" width="90%">
</p>

## 📖 Overview

Research on Arabic sign language recognition still lags behind work on languages such as American Sign Language, and one major reason is data: public Arabic alphabet datasets tend to be small and recorded in clean, controlled settings. Models trained on them often fail once they meet a real webcam feed with poor light, a busy background or a hand held at an unusual angle.

**ASLAD-190K** was built to close this gap. It contains **190,000 labeled RGB images** of the **32 letters of the Arabic Sign Language (ArSL) alphabet**, deliberately recorded in varied and difficult conditions so that models trained on it are better prepared for real use.

| | |
|---|---|
| **Images** | 190,000 labeled RGB images (JPEG, varying resolutions) |
| **Classes** | 32 Arabic alphabet signs (one folder per letter) |
| **Images per class** | ≈ 5,108 – 7,092 |
| **Signers** | 2 |
| **Cameras** | 2 webcams (HP HD Camera, HP TrueVision HD) |
| **Validation** | Labels checked by Arabic Sign Language experts |
| **Size** | ≈ 2.8 GB |

## 📷 Data Collection

Two signers performed the letters in front of two different webcams, and the images were recorded with a Python pipeline built on **CVZone**, **OpenCV** and **MediaPipe**.

Recording conditions were changed on purpose throughout the sessions, so the dataset reflects what a recognition system faces outside the lab:

| Factor | Variations |
|---|---|
| **Lighting** | Low · Medium · High |
| **Distance** | Close · Far |
| **Rotation** | 2D and 3D hand rotations |
| **Background** | Simple · Complex |

Each letter's images are stored in their own folder, and the labels were reviewed with the help of the *École des Jeunes Sourds-Muets*, El Mansourah, Constantine, Algeria.

## ✋ Landmark Angle Features

Besides the raw images, ASLAD-190K includes **geometric descriptors of the hand**:

- **21 hand keypoints** (x, y, z) from the MediaPipe Hand Landmarker
- **26 joint angles** derived from those keypoints, which capture the pose of the fingers and stay stable even when the image itself is dark or noisy

These descriptors come as a CSV file for a **balanced subset of 96,000 images (3,000 per letter)**. To build it, we first kept only the 105,027 images in which MediaPipe could locate the hand, then randomly under-sampled each class to the same size.

## 📥 Download

| Source | Link |
|---|---|
| **Mendeley Data** | https://doi.org/10.17632/2fgpn5dwgc.2 |
| **Kaggle** | https://www.kaggle.com/datasets/boulesnane/aslad-190k-arabic-sign-language-alphabet-dataset |
| **Hugging Face** | https://huggingface.co/datasets/aboulesnane/ASLAD-190K |
| **Data descriptor (preprint)** | https://osf.io/preprints/osf/n236q_v2 |

## 🧠 Benchmark

As a reference model, we built a **hybrid CNN–Random Forest**: a CNN learns visual features from the images, these are joined with the landmark angles, and a 100-tree Random Forest makes the final prediction.

**Static evaluation** (balanced subset, 80/20 train/test split):

| Model | Test accuracy |
|---|---|
| CNN-RF (grayscale) | **99.96%** |
| CNN-RF (RGB) | **99.95%** |

**Live webcam test**: every letter was tried in 54 combinations of lighting, distance, rotation and background (1,728 trials in total). Here the gap between models widens sharply. The **CNN-RF (RGB)** model had the best overall success rate (**59.09%**), ahead of InceptionV3, YOLOv8 and ResNet152, which suggests that hand-shape features help most when image quality drops.

Full details: [Boulesnane et al., *Neural Computing and Applications*, 2025](https://doi.org/10.1007/s00521-024-10729-7).

## 📑 Citation

If you use ASLAD-190K, please cite:

> Boulesnane, A., Bellil, L. & Ghiri, M.G. A hybrid CNN-random forest model with landmark angles for real-time Arabic sign language recognition. *Neural Comput & Applic* **37**(4), 2641–2662 (2025). https://doi.org/10.1007/s00521-024-10729-7

**BibTeX**

```bibtex
@article{Boulesnane2025,
  author  = {Boulesnane, Abdennour and Bellil, Lyna and Ghiri, Maissoun Ghouzlen},
  title   = {A hybrid CNN-random forest model with landmark angles for real-time Arabic sign language recognition},
  journal = {Neural Computing and Applications},
  volume  = {37},
  number  = {4},
  pages   = {2641--2662},
  year    = {2025},
  month   = feb,
  issn    = {1433-3058},
  doi     = {10.1007/s00521-024-10729-7},
  url     = {https://doi.org/10.1007/s00521-024-10729-7}
}
```

**RIS** (for Zotero, Mendeley, EndNote)

```
TY  - JOUR
AU  - Boulesnane, Abdennour
AU  - Bellil, Lyna
AU  - Ghiri, Maissoun Ghouzlen
PY  - 2025
DA  - 2025/02/01
TI  - A hybrid CNN-random forest model with landmark angles for real-time Arabic sign language recognition
JO  - Neural Computing and Applications
SP  - 2641
EP  - 2662
VL  - 37
IS  - 4
SN  - 1433-3058
UR  - https://doi.org/10.1007/s00521-024-10729-7
DO  - 10.1007/s00521-024-10729-7
ID  - Boulesnane2025
ER  -
```

You may also cite the dataset itself:

```bibtex
@dataset{boulesnane2024aslad,
  title     = {ASLAD-190K: Arabic Sign Language Alphabet Dataset consisting of 190,000 Images},
  author    = {Boulesnane, Abdennour and Bellil, Lyna and Ghiri, Maissoun Ghouzlen},
  publisher = {Mendeley Data},
  version   = {2},
  year      = {2024},
  doi       = {10.17632/2fgpn5dwgc.2}
}
```

## 🔗 Related Work by the Authors

- Bellil, L., Ghiri, M.G. & Boulesnane, A. Empowering Deaf Community in Healthcare Communication: 1D-CNN-Based Algerian Sign Language Recognition System. *6th International Conference on Pattern Analysis and Intelligent Systems (PAIS)*, El Oued, Algeria, 2024, pp. 1–7. https://doi.org/10.1109/PAIS62114.2024.10541233

## 👥 Authors

- **Abdennour Boulesnane**: BIOSTIM Laboratory, Faculty of Medicine, Salah Boubnider University Constantine 3, Algeria · [aboulesnane.net](https://aboulesnane.net)
- **Lyna Bellil**: Faculty of NTIC, Abdelhamid Mehri University Constantine 2, Algeria
- **Maissoun Ghouzlen Ghiri**: Faculty of NTIC, Abdelhamid Mehri University Constantine 2, Algeria

## 🙏 Acknowledgements

Our thanks go to the staff of the *École des Jeunes Sourds-Muets* in El Mansourah, Constantine, Algeria, who helped us check the dataset labels.
