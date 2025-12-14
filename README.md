# AI-Model-Pipeline

**Course**: CAS2105 – Artificial Intelligence  
**Assignment**: Homework 6 – Mini AI Pipeline Project  
**Student**: XU XIANGFENG (2022148100)

---

## 1. Introduction

This project implements a simple artificial intelligence pipeline for binary image classification,
specifically distinguishing **cats** and **dogs**.  
The goal is not to achieve state-of-the-art performance, but to experience the **complete AI workflow**,
including task definition, baseline design, pipeline implementation, evaluation, and reflection.

We first design a naïve rule-based baseline using simple image statistics, and then compare it with
a learning-based pipeline using a convolutional neural network (CNN).

---

## 2. Task Definition

- **Task**: Binary image classification (Cat vs Dog)
- **Motivation**:  
  Cat vs Dog classification is a classic computer vision benchmark.  
  It is simple enough to implement but highlights the difference between heuristic-based methods
  and learned deep learning models.

### Input / Output

- **Input**: RGB images resized to **150 × 150**
- **Output**: Binary label  
  - `0` = Cat  
  - `1` = Dog

### Success Criterion

The system is considered successful if it achieves high classification accuracy
on a held-out validation or test set.

---

## 3. Methods

### 3.1 Naïve Baseline

**Method Description**  
Each image is converted to grayscale, and the average pixel brightness is computed.
A fixed threshold is applied:
- Lower average brightness → **Cat**
- Higher average brightness → **Dog**

**Why Naïve**  
- No learning from data  
- Uses only a single handcrafted heuristic  
- Ignores spatial structure, texture, and semantic features

**Expected Failure Cases**
- Dark-colored dogs
- Bright-background cat images
- Sensitivity to lighting and background variations

---

### 3.2 AI Pipeline (CNN-Based)

**Model Used**
- Convolutional Neural Network (CNN) implemented with **TensorFlow / Keras**

**Pipeline Stages**
1. **Preprocessing**  
   - Resize images to 150 × 150  
   - Normalize pixel values to [0, 1]
2. **Feature Extraction**  
   - Multiple convolutional layers with max pooling
3. **Classification**  
   - Fully connected layers with sigmoid output
4. **Decision**  
   - Binary classification based on sigmoid probability

**Design Justification**  
CNNs can automatically learn hierarchical visual features such as edges, textures, and shapes,
making them much more robust than handcrafted heuristics.

---

## 4. Experiments

### 4.1 Dataset

- **Source**: Public Cats vs Dogs image dataset
- **Total Images**: 4,000

**Dataset Split**
- Training set: 2,000 (1,000 cats + 1,000 dogs)
- Validation set: 1,000 (500 cats + 500 dogs)
- Test set: 1,000 (500 cats + 500 dogs)

**Preprocessing**
- Resize to 150 × 150
- Normalize to [0, 1]
- No data augmentation

---

### 4.2 Evaluation Metric

- **Accuracy**  
  Chosen because the dataset is balanced between the two classes.

---

### 4.3 Results

| Method        | Accuracy |
|--------------|----------|
| Baseline     | 0.425    |
| AI Pipeline  | 0.708    |

#### Qualitative Examples

1. Images with complex backgrounds were often misclassified by the baseline due to brightness,
   while the CNN correctly identified the animal.
2. Dark-colored dogs were frequently classified as cats by the baseline, but correctly classified
   by the CNN using shape and texture cues.
3. In ambiguous cases (unusual poses or occlusion), both methods sometimes failed, highlighting
   task difficulty.

---

## 5. Reflection and Limitations

The CNN-based pipeline performed significantly better than the naïve baseline,
even with a relatively small dataset.
The brightness-based baseline was easy to implement but failed under realistic conditions.
Choosing a simple yet meaningful baseline was one of the main challenges.
Training the CNN required careful tuning to avoid overfitting.
Accuracy is suitable for this balanced dataset, but it does not capture confidence or error types.
With more time and computing resources, data augmentation and transfer learning
would be explored to further improve performance.
