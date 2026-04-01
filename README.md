# Implicit Shape Model for Plant Detection

An object detection system using Implicit Shape Model (ISM) with SIFT features, K-Means clustering, and a Hough-style voting procedure.

This was a group project for the Automatic Image Analysis course.


## Project Structure

```
├── training.ipynb          
├── detection.ipynb         
├── requirements.txt
├── README.md
└── data/                   
    ├── plants/             
    ├── backgrounds/        
    └── plantsbackground/   
```


## What It Does

1. Extract SIFT keypoints and descriptors from object and background images
2. Apply Non-Maximum Suppression (NMS) to filter weak keypoints
3. Cluster descriptors into visual words using K-Means (K=16)
4. Compute displacement vectors from each keypoint to the object center
5. On test images: match keypoints to clusters, cast votes using learned displacements, and localize the object via a voting grid


## How to Run

1. Install dependencies
```
pip install -r requirements.txt
```

2. Run `training.ipynb` first, this extracts features, clusters them, and saves the model

3. Run `detection.ipynb`, this loads the trained model and detects objects in test images


## Results

The model successfully localizes plants in most test images. Performance is strong when the background is relatively clean, but degrades in cluttered scenes.


