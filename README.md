# Anomaly Detection in Well Log Data using Ensemble GANs and GMM

This repository contains code and resources for anomaly detection in well log data. The study compares Ensemble Generative Adversarial Networks (EGANs) and Gaussian Mixture Models (GMM) for identifying anomalies in geophysical datasets, particularly focusing on analyzing well log data from the North Sea Dutch region.

---

## Overview

This project explores and demonstrates the efficacy of **EGANs** for detecting anomalies in well log data. The dataset includes **Gamma Ray (GR)**, **Bulk Density (RHOB)**, **Sonic Travel Time (DT)**, and **Neutron Porosity (NPHI)** measurements. EGANs are compared with **GMM**, a traditional method, for their ability to detect outliers and anomalies across these datasets.

### Key Features:
- **EGANs for Anomaly Detection:** Enhanced anomaly detection using ensemble models to capture complex data distributions.
- **GMM:** A traditional Gaussian Mixture Model for anomaly detection.
- **Visualization:** Resulting plots and visualizations showing how anomalies are detected in well log data.

---

## Repository Structure
```
Dataset/
├── Original dataset/
├── Train/
└── Test/
Figures/
GMM and GAN CODES/
GMM Results/
GAN Results/
```


### Dataset Folder:
Contains the well log datasets for training, testing, and original data. The datasets include well log data for multiple wells including F17-04 and F15-A-01.

### GMM and GAN CODES:
Contains Python scripts and Jupyter notebooks for running GMM and EGAN models, preprocessing the data, and performing anomaly detection.

### Figures:
Includes visualizations and plots for model results, such as contour plots and anomaly detection visualizations.

---

## Getting Started

To replicate the results or run the code locally, follow these instructions.

### Prerequisites

Make sure you have Python installed along with the following libraries:
f
- NumPy
- Pandas
- Scikit-learn
- Matplotlib

You can install them using pip:
pip install numpy pandas scikit-learn matplotlib


### Running the Code

1. Clone the repository:

   ```bash
   git clone https://github.com/ARhaman/EGANs-vs.GMM.git
cd EGANs-vs.GMM


## Prepare the dataset:

Place the original well log data in the Dataset/Original dataset folder.
Run the code:

The Jupyter notebooks in the GMM and GAN CODES folder will guide you through the preprocessing steps and model training.
You can also run Python scripts for model evaluation and anomaly detection.
Check Results:
Visualizations of the anomaly detection results are stored in the Figures/ folder.
The results include contour plots for each of the well logs.
## Results

EGANs outperform GMM across all four log curves on the North Sea Dutch dataset:

| Log curve | EGANs (Precision / F1) | GMM (Precision / F1) |
|---|---|---|
| Gamma Ray (GR)        | 0.62 / 0.76 | 0.38 / 0.54 |
| Sonic Travel Time (DT)| 0.70 / 0.79 | 0.56 / 0.71 |
| Neutron Porosity (NPHI)| 0.53 / 0.68 | 0.47 / 0.61 |
| Bulk Density (RHOB)   | 0.52 / 0.67 | 0.50 / 0.65 |
Example plot: 
![GR anomaly detection](Figures/gr_contour.png)

## References

1. [Waylong O. "GANS for Anomaly Detection"](https://github.com/waylongo/Gans-for-anomaly-detection).
2. Goodfellow, Ian, Jean Pouget-Abadie, Mehdi Mirza, Bing Xu, David Warde-Farley, Sherjil Ozair, Aaron Courville, and Yoshua Bengio. "Generative adversarial nets." In *Advances in neural information processing systems*, pp. 2672-2680. 2014.
3. Brock, Andrew, Jeff Donahue, and Karen Simonyan. "Large scale GAN training for high fidelity natural image synthesis." *arXiv preprint arXiv:1809.11096* (2018).
4. Reynolds, D. "Gaussian Mixture Models". *Encyclopedia of Biometrics*, pp.827-832, 2015.
5. Bishop, C. *Pattern Recognition and Machine Learning (Information Science and Statistics)*. Springer-Verlag New York, Inc., Secaucus, NJ, USA, 2006.
6. Stauffer, C., and Grimson, W. "Adaptive background mixture models for real-time tracking". *Proceedings. 1999 IEEE Computer Society Conference on Computer Vision and Pattern Recognition* (Cat. No PR00149).
7. Krishnapuram, R., and Keller, J. M. "A possibilistic approach to clustering", *IEEE Transactions on Fuzzy Systems*, vol. 1, no. 2, pp. 98-110, 1993.
8. Al-Fakih, A., Koeshidayatullah, A., Mukerji, T., & Kaka, S. I. (2024). "Enhanced anomaly detection in well log data through the application of ensemble GANs," *Journal of Geophysical Research*.



## How to Cite

If you use this code or data, please cite:

> Al-Fakih, A., Koeshidayatullah, A., Mukerji, T., & Kaka, S. I. (2026).
> Enhanced anomaly detection in well log data through the application of ensemble GANs.
> *Applied Computing and Geosciences*, 29, 100316.
> https://doi.org/10.1016/j.acags.2025.100316

```bibtex
@article{alfakih2026egans,
  title   = {Enhanced anomaly detection in well log data through the application of ensemble GANs},
  author  = {Al-Fakih, Abdulrahman and Koeshidayatullah, Ardiansyah and Mukerji, Tapan and Kaka, SanLinn I.},
  journal = {Applied Computing and Geosciences},
  volume  = {29},
  pages   = {100316},
  year    = {2026},
  doi     = {10.1016/j.acags.2025.100316}
}
```

## Acknowledgments
Tapan Mukerji, A., Koeshidayatullah, and SanLinn I. Kaka for their support and guidance throughout this project.
The Python community and contributors to the libraries used in this project.

## Contact
If you have any questions, feel free to contact me at:
Email: alja2014ser@gmail.com


cff-version: 1.2.0
message: "If you use this software, please cite the associated paper."
authors:
  - family-names: Al-Fakih
    given-names: Abdulrahman
    orcid: "https://orcid.org/0000-0001-7583-768X"
  - family-names: Koeshidayatullah
    given-names: Ardiansyah
  - family-names: Mukerji
    given-names: Tapan
  - family-names: Kaka
    given-names: SanLinn I.
title: "EGANs vs GMM for Well Log Anomaly Detection"
preferred-citation:
  type: article
  title: "Enhanced anomaly detection in well log data through the application of ensemble GANs"
  journal: "Applied Computing and Geosciences"
  volume: 29
  start: 100316
  year: 2026
  doi: "10.1016/j.acags.2025.100316"
  authors:
    - family-names: Al-Fakih
      given-names: Abdulrahman
    - family-names: Koeshidayatullah
      given-names: Ardiansyah
    - family-names: Mukerji
      given-names: Tapan
    - family-names: Kaka
      given-names: SanLinn I.
