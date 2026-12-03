# ImageSegLab

A Python-based image segmentation project exploring classical clustering and graph-based segmentation methods.

## Project Background

ImageSegLab originates from COMP8535 Computer Vision coursework completed during my Master's studies at the Australian National University (ANU).

The original coursework explored:

- Custom K-Means clustering
- OpenCV K-Means clustering
- An initial graph-based segmentation approach inspired by Normalized Cut

Independent redevelopment began in December 2026, focusing on algorithmic correctness, reproducibility, code quality, and experimental evaluation while preserving the original implementation approach.

## Implemented Features

- Notebook-based implementation of custom RGB K-Means.
- Euclidean distance-based cluster assignment.
- Mean-based centroid updates.
- Empty-cluster handling by retaining previous centroids.
- Reproducible random initialization using an independent NumPy random number generator.
- Local image loading using a small subset of CIFAR-10 images.
- Explicit input validation for RGB image shape and data type, cluster count, iteration count, and random seed.
- Optional detailed segmentation outputs, including pixel-level cluster labels and floating-point cluster centroids.
- Backward-compatible image-only output for existing segmentation workflows.
- Within-cluster sum of squares (WCSS) calculation using floating-point cluster centroids.
- Experimental evaluation of the relationship between cluster count and inertia.

## Technical Stack

- Python
- NumPy
- OpenCV
- SciPy
- Matplotlib
- Jupyter Notebook

## Setup

Install the required dependencies:

```bash
python -m pip install -r requirements.txt
```

Open `comp8535_revised.ipynb` using Jupyter Notebook or Visual Studio Code.

The notebook currently requires local image files in the `data/` directory. Dataset files are not included in the repository.

## Current Limitations

- Custom K-Means currently supports only nonempty uint8 RGB images. Grayscale, RGBA, and floating-point images are not supported.
- Empty-cluster handling does not guarantee that all requested clusters are occupied.
- Random centroid initialization may lead to different local optima.
- Convergence history, iteration count, and convergence status are not yet exposed.
- If the maximum iteration count is reached before convergence, the final centroids may not equal the means of the final assigned clusters.
- Color-only K-Means does not incorporate spatial information.
- The original OpenCV K-Means implementation has not yet been systematically validated.
- The original graph-based segmentation implementation requires mathematical and implementation corrections.
- Automated tests and reproducible benchmark experiments are not yet available.
- Dataset preparation is not yet fully automated.
- The implementation remains notebook-based and has not yet been modularized.