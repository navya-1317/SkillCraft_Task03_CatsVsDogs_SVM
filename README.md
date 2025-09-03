# SkillCraft Internship – Task 3: Cats vs Dogs Classification using SVM

## 📌 Objective
The objective of this task was to **classify images of cats and dogs** using a **Support Vector Machine (SVM)**.  
The dataset was preprocessed, features were extracted, and both **Linear** and **RBF kernel SVM models** were trained and evaluated.

---

## 📂 Dataset
- **Source:** Provided by SkillCraft Technology (Kaggle dataset reference)
- **Classes:** `Cats` and `Dogs`
- **Format:** JPG images
- **Preprocessing:** Images resized to 64×64 and converted to grayscale for efficient computation.

---

## 🔹 Steps Taken

### 1. Data Preparation
- Loaded the dataset from the provided Kaggle source.
- Resized all images to **64×64 pixels**.
- Converted images to **grayscale**.
- Labeled data:  
  - `0` → Cat  
  - `1` → Dog

### 2. Feature Extraction
- Flattened grayscale images into **1D feature vectors**.
- Standardized features using **StandardScaler**.

### 3. Model Training
- Split dataset into **80% train** and **20% test** sets (stratified split).
- Trained **two SVM models**:
  - **Linear SVM**
  - **RBF SVM**

### 4. Model Evaluation
- Compared models based on accuracy.
- Selected the best-performing model for final deployment.

### 5. Model Saving
- Saved the trained model, scaler, and image size configuration using `joblib`.

---

## 📊 Results

| Model       | Accuracy |
|-------------|----------|
| Linear SVM  | 51.46%   |
| RBF SVM     | 61.88%   |

✅ **Final Model Selected:** RBF SVM (Higher accuracy)

---

## 📌 Insights
- The RBF kernel outperformed the Linear SVM by ~10%.
- Feature scaling significantly improved convergence and performance.
- Resizing images and converting to grayscale reduced computational cost while retaining reasonable accuracy.
- Using a small subset (~1,200 samples per class) allowed fast training in Google Colab without memory issues.

---

## 🖼 Sample Prediction
```plaintext
Predicted: Dog  
Actual: Dog
