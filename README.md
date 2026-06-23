# Fashion MNIST — CNN Image Classifier

A Convolutional Neural Network (CNN) built with TensorFlow/Keras to classify clothing images from the [Fashion MNIST](https://github.com/zalandoresearch/fashion-mnist) dataset. The model achieves ~91% test accuracy across 10 clothing categories.

---

## Dataset

The [Fashion MNIST](https://github.com/zalandoresearch/fashion-mnist) dataset contains 70,000 grayscale images (28×28 pixels) across 10 classes:

| Label | Class |
|-------|-------|
| 0 | T-shirt/top |
| 1 | Trouser |
| 2 | Pullover |
| 3 | Dress |
| 4 | Coat |
| 5 | Sandal |
| 6 | Shirt |
| 7 | Sneaker |
| 8 | Bag |
| 9 | Ankle boot |

- **Training set:** 60,000 images
- **Test set:** 10,000 images

---

## Model Architecture

```
Input (28×28×1)
│
├── Conv2D(32, 3×3, ReLU)
├── MaxPooling2D(2×2)
├── Dropout(0.2)
│
├── Conv2D(64, 3×3, ReLU)
├── MaxPooling2D(2×2)
│
├── Flatten
├── Dense(128, ReLU)
├── Dropout(0.5)
│
└── Dense(10, Softmax)
```

- **Optimizer:** Adam
- **Loss:** Categorical Crossentropy
- **Epochs:** 10
- **Batch size:** 64
- **Validation split:** 20%

---

## Results

| Metric | Score |
|--------|-------|
| Test Accuracy | ~91% |
| Best Class (Trouser) | F1: 0.99 |
| Weakest Class (Shirt) | F1: 0.74 |

The model performs excellently on visually distinct classes (trousers, sandals, bags) and struggles slightly with similar-looking classes (shirt vs. coat/pullover).

---

## Project Structure

```
fashion-mnist-cnn/
├── data/
│   ├── fashion-mnist_train.csv
│   ├── fashion-mnist_test.csv
│   ├── train-images-idx3-ubyte
│   ├── train-labels-idx1-ubyte
│   ├── t10k-images-idx3-ubyte
│   └── t10k-labels-idx1-ubyte
├── fashion_mnist_cnn.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/fashion-mnist-cnn.git
cd fashion-mnist-cnn
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Download the dataset

Download the CSV files from [Kaggle](https://www.kaggle.com/datasets/zalando-research/fashionmnist) and place them in the `data/` folder.

### 4. Run the notebook

```bash
jupyter notebook fashion_mnist_cnn.ipynb
```

---

## Dependencies

- Python 3.8+
- TensorFlow 2.x
- NumPy
- Pandas
- Matplotlib
- Seaborn
- scikit-learn

---

## Author

**Omar Metwally**
