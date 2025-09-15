# Face Recognition and Reconstruction 

**Author:** Saransh Yadav  

## Project Overview
This repository demonstrates face recognition and reconstruction using Principal Component Analysis (PCA) on the Olivetti Faces dataset. It explores dimensionality reduction, variance retention, and noise suppression effects on recognition accuracy and reconstruction quality.

---

## Features
- **Face Recognition**
  - Achieved **97.5% accuracy** on the test set using PCA retaining 90% variance.
  - Evaluated the impact of reduced variance thresholds (80% and 50%) on recognition:
    - 80% variance: 80% accuracy
    - 50% variance: 30% accuracy
- **Face Reconstruction**
  - Reconstructed faces with varying variance levels.
  - 80% variance preserves most facial features, 50% variance leads to blurry images.
- **Noise Suppression**
  - Added Gaussian noise (σ = 0.05, 0.1, 0.2) to face images.
  - PCA-based denoising shows better preservation with lower noise levels.
  - Recognition accuracy decreases moderately with noise (e.g., 95% at σ=0.1).

---

## Methodology
1. **PCA for Dimensionality Reduction**
   - Extracted eigenfaces based on variance thresholds.
   - Used reduced features for training and testing.
2. **Face Recognition**
   - Tested PCA features on the dataset to calculate accuracy.
3. **Face Reconstruction**
   - Reconstructed images by reversing PCA projection.
4. **Noise Suppression**
   - Applied Gaussian noise and performed PCA-based reconstruction to denoise images.

---

## Results Summary
| Variance Retention | Accuracy | Observations |
|------------------|---------|-------------|
| 90%               | 97.5%   | High-quality recognition and reconstruction |
| 80%               | 80%     | Slight loss of features, still recognizable |
| 50%               | 30%     | Significant loss of facial details |

| Noise σ | Accuracy | Observation |
|----------|---------|------------|
| 0.05     | ~97%    | Minimal impact |
| 0.1      | 95%     | Moderate impact |
| 0.2      | Lower   | Significant blurring |

---

## Dependencies
- Python 3.x  
- NumPy  
- Pandas  
- scikit-learn  
- Matplotlib  

---

## Usage
1. Clone the repository.  
2. Load the Olivetti Faces dataset.  
3. Run the Jupyter notebook to see PCA-based face recognition, reconstruction, and noise suppression experiments.  
4. Visualize results and accuracy metrics directly in the notebook.

---

## Conclusion
- PCA effectively reduces dimensionality while maintaining recognition accuracy.  
- Retaining higher variance improves both recognition and reconstruction quality.  
- PCA also acts as a denoising tool, mitigating Gaussian noise in face images.
