# Detectron2 Instance Segmentation on EM Platelet Dataset

## Overview

This project demonstrates the application of **Detectron2**, a state-of-the-art instance segmentation framework, fine-tuned on a custom Electron Microscopy (EM) dataset for detecting and segmenting platelets and cellular structures.

---

## About Detectron2

### What is Detectron2?

**Detectron2** is a PyTorch-based computer vision library developed by Meta AI (formerly Facebook AI Research) that provides state-of-the-art detection and segmentation algorithms. It is designed for research and production use, offering a modular and flexible framework for building custom computer vision applications.

![Detectron2 Architecture](Detectron2.png)

### Key Applications of Detectron2

Detectron2 is widely used for various computer vision tasks including:

1. **Object Detection**: Identifying and locating objects within images using bounding boxes
2. **Instance Segmentation**: Detecting individual objects and generating precise pixel-level masks around each instance
3. **Semantic Segmentation**: Classifying every pixel in an image into predefined categories
4. **Keypoint Detection**: Identifying specific anatomical or structural landmarks in images
5. **Panoptic Segmentation**: Combining instance and semantic segmentation for comprehensive scene understanding

### Industry Applications

- **Medical Imaging**: Diagnosis and analysis of medical images
- **Microscopy**: Automated analysis of biological samples, cellular structures, and tissue samples
- **Autonomous Vehicles**: Object detection for autonomous driving systems
- **Surveillance**: People and object detection in security applications
- **Robotics**: Scene understanding for robotic manipulation and navigation
- **Satellite Imagery**: Land use classification and change detection

---

## Project Details

### Dataset: EM Platelet Dataset

This project fine-tunes Detectron2 on a custom **Electron Microscopy (EM) Dataset** containing high-resolution microscopic images of platelets and cellular structures.

#### Dataset Characteristics

- **Source**: Electron Microscopy images of platelets
- **Annotation Format**: COCO JSON format using polygon-based annotations
- **Annotation Tool**: makesense.ai
- **Classes**: Primarily focused on detecting cells/platelets
- **Split**: 
  - Training set: Contains annotated training samples
  - Validation set: Used for model evaluation during training
  - Test set: Used for final model evaluation
- **Image Type**: High-resolution scientific microscopy images

#### Annotation Process

Images were annotated using polygon tools to precisely delineate the boundaries of individual cells and platelets. Annotations were exported in the COCO JSON format, which is compatible with Detectron2's data loading pipeline.

---

## Model Architecture and Training

### Backbone Architecture

This project utilizes **Mask R-CNN** with an **X-101-32x8d FPN** backbone, configured specifically for the EM platelet segmentation task:

- **Model**: Mask R-CNN (Region-based Convolutional Neural Network)
- **Backbone**: ResNeXt-101-32x8d with Feature Pyramid Network (FPN)
- **Configuration File**: `config_parasite_mask_rcnn_X_101_32x8d_FPN_3x.yaml`

This architecture is chosen for its superior performance on instance segmentation tasks, especially for small objects commonly found in microscopy images.

---

## Results and Performance

### Fine-tuned Model Performance

After fine-tuning on the EM platelet dataset, the model demonstrates strong instance segmentation capabilities:

![Fine-tuned Detectron2 Results](Finetuned_Detectron2.png)

### Key Results

The fine-tuned model successfully:

1. **Detects Individual Platelets**: Accurately identifies and localizes individual cells/platelets within EM images
2. **Generates Precise Segmentation Masks**: Produces high-precision pixel-level masks around each detected object
3. **Handles Overlapping Structures**: Effectively segments closely packed or overlapping cellular structures
4. **Maintains High Accuracy**: Demonstrates strong performance across the test dataset with consistent detection rates

### Evaluation Metrics

The model's performance is measured using standard instance segmentation metrics:

- **Average Precision (AP)**: Overall detection accuracy across IoU thresholds
- **AP50 and AP75**: Precision at different Intersection over Union (IoU) thresholds
- **Area Metrics**: Performance differentiated by object size (small, medium, large)

#### Sample Results

The `Result.csv` file contains detailed detection results including:
- **File Name**: Source image filename
- **Class Name**: Object class (Cells)
- **Object Number**: Instance ID
- **Area**: Pixel area of detected object
- **Centroid**: 3D center coordinates of the detected structure
- **Bounding Box**: Coordinates defining the detection bounding box

Example detection statistics show the model detecting multiple platelets per image with varying areas (ranging from 236 to 168,620 pixels), demonstrating robustness across different object scales.

---

## Project Structure

```
.
├── README.md                                          # Project documentation
├── Detectron2.png                                     # Detectron2 architecture overview
├── Finetuned_Detectron2.png                          # Results visualization
├── sample_EM_Dataset.png                             # Sample EM microscopy image
├── 329_Detectron2_intro.ipynb                        # Introduction notebook
├── Detectron2_Instance_3D_EM_Platelet.ipynb          # Main training notebook
├── config_parasite_mask_rcnn_X_101_32x8d_FPN_3x.yaml# Model configuration
├── Detectron2_Models/                                # Trained model directory
│   ├── model_final.pth                               # Final trained model weights
│   ├── metrics.json                                  # Training metrics
│   ├── config.yaml                                   # Model configuration
│   └── events.out.tfevents.*                         # TensorBoard event files
├── train/                                            # Training data
│   └── train.json                                    # Training annotations
├── val/                                              # Validation data
│   └── val.json                                      # Validation annotations
└── test/                                             # Test data and results
    ├── Result.csv                                    # Detection results
    └── test_results_instance/                        # Visualized results
```

---

## Getting Started

### Requirements

- Python 3.7+
- PyTorch (with CUDA support recommended)
- Detectron2
- OpenCV
- NumPy
- Jupyter Notebook

### Installation

```bash
# Install PyTorch (with CUDA)
pip install torch torchvision torchaudio pytorch-cuda=11.8 -c pytorch -c nvidia

# Install Detectron2
pip install 'git+https://github.com/facebookresearch/detectron2.git'

# Install additional dependencies
pip install pyyaml==5.1
pip install opencv-python
pip install numpy
```

### Usage

1. **Training**: Run the `Detectron2_Instance_3D_EM_Platelet.ipynb` notebook to train the model on your dataset
2. **Inference**: Use the trained model weights to perform segmentation on new images
3. **Evaluation**: Generate results and metrics on the test dataset

---

## Key Findings

✅ **Successful Fine-tuning**: The pre-trained Detectron2 model was successfully adapted to the EM platelet domain  
✅ **High Detection Accuracy**: The model achieves robust performance on microscopy images despite domain shift from natural images  
✅ **Scalability**: The model handles objects of varying sizes effectively  
✅ **Precise Segmentation**: Generated masks closely align with true platelet boundaries  

---

## Future Improvements

- Evaluate additional backbone architectures (e.g., ResNet-50, EfficientDet)
- Implement ensemble methods for improved robustness
- Test on additional EM datasets from different sources
- Optimize model for real-time inference on resource-constrained devices
- Explore transfer learning from other microscopy domain datasets

---

## References

- [Detectron2 GitHub Repository](https://github.com/facebookresearch/detectron2)
- [Detectron2 Documentation](https://detectron2.readthedocs.io/)
- [Mask R-CNN Paper](https://arxiv.org/abs/1703.06870)
- [COCO Dataset Format](https://cocodataset.org/)

---

## Author Notes

This project demonstrates the power of transfer learning in computer vision, showing how models trained on large-scale natural image datasets can be effectively adapted to specialized scientific imaging tasks with minimal fine-tuning on domain-specific data.

