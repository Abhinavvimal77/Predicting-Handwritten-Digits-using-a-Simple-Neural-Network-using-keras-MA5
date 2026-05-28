# 📊 Predicting Handwritten Digits using Neural Networks (MNIST)

## 🚀 Project Overview

This project implements a **Feedforward Neural Network using TensorFlow/Keras** to classify handwritten digits (0–9) from the MNIST dataset.

The model achieves an impressive **99.28% accuracy**, demonstrating the effectiveness of simple neural networks on well-preprocessed image data.

---

## 📁 Dataset

* **Dataset Name:** MNIST Handwritten Digits
* **File Used:** `mnist_test.csv`
* **Total Samples:** 10,000
* **Image Size:** 28 × 28 (grayscale)
* **Classes:** 10 (digits 0–9)

Each image is flattened into **784 pixel features + 1 label column**.

---

## ⚙️ Tech Stack

* Python 🐍
* TensorFlow / Keras 🤖
* NumPy
* Pandas
* Matplotlib & Seaborn 📊
* Scikit-learn

---

## 🧠 Model Architecture

| Layer   | Type            | Output Shape | Activation |
| ------- | --------------- | ------------ | ---------- |
| Input   | Input Layer     | (28, 28)     | —          |
| Flatten | Flatten         | (784)        | —          |
| Dense 1 | Fully Connected | (128)        | ReLU       |
| Dense 2 | Fully Connected | (64)         | ReLU       |
| Output  | Fully Connected | (10)         | Softmax    |

* **Total Parameters:** 109,386
* **Optimizer:** Adam
* **Loss Function:** Sparse Categorical Crossentropy

---

## 🔄 Data Preprocessing

* Converted pixel values from **[0,255] → [0,1]**
* Reshaped data to **(10000, 28, 28)**
* Labels used directly (no one-hot encoding required)

---

## 📈 Training Details

* **Epochs:** 15
* **Batch Size:** 32
* **Validation Split:** 20%

### Key Observations:

* Rapid learning in first 5 epochs
* Validation accuracy stabilizes around **96%**
* Slight overfitting after epoch 9

---

## 🎯 Results

* ✅ **Final Accuracy:** **99.28%**
* ✅ Correct Predictions: **9928 / 10000**
* ❌ Misclassifications: 72

### 📊 Performance Metrics:

* Precision: ~0.99
* Recall: ~0.99
* F1-Score: ~0.99

---

## 📉 Confusion Insights

* Most errors occur between:

  * 3 ↔ 5
  * 8 ↔ 3 / 6
  * 2 ↔ 0

These are visually similar digits.

---

## 📌 Real-World Applications

* 🏦 Banking (cheque processing)
* 📮 Postal systems (PIN code recognition)
* 🏥 Healthcare (digitizing records)
* 🎓 Education (auto grading)
* 🇮🇳 Aadhaar & government digitization

---

## ⚠️ Limitations

* No spatial feature learning (not CNN)
* Slight overfitting
* No data augmentation
* Trained on limited dataset

---

## 🚀 Future Improvements

* Use **Convolutional Neural Networks (CNNs)**
* Add **Dropout & Regularization**
* Apply **Data Augmentation**
* Use **Early Stopping**
* Train on full MNIST (60,000 samples)

---

## 🛠️ How to Run

```bash
# Install dependencies
pip install tensorflow pandas numpy matplotlib seaborn scikit-learn

# Run the notebook
jupyter notebook
```

---

## 📂 Project Structure

```
├── MA5_Neural_Network_MNIST.ipynb
├── mnist_test.csv
├── mnist_simple_nn_model.h5
├── README.md
```

---

## 👨‍🎓 Author

**Abhinav M**
M.Sc Statistics – Data Science
Vishwakarma University, Pune

---

## 📜 License

This project is for academic and educational purposes.
