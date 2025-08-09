# Neural Network Explorations: Image Classification and Stock Forecasting

This repository showcases the implementation of three different neural network models to tackle distinct machine learning problems. It serves as a practical introduction to building:
1.  An **Artificial Neural Network (ANN)** for image classification.
2.  A **Convolutional Neural Network (CNN)** for the same image classification task, highlighting its architectural advantages.
3.  An **Extreme Learning Machine (ELM)** for a time-series regression task (stock return prediction).

---

## 🚀 Models in this Project

### 1. ANN for MNIST Classification (`1_ANN_MNIST_Classification.ipynb`)
A foundational fully-connected neural network designed to classify handwritten digits from the MNIST dataset.

* **Architecture**: `Flatten` -> `Dense(128, relu)` -> `Dense(32, relu)` -> `Dense(10, softmax)`
* **Purpose**: Demonstrates the basics of building a neural network, including data preprocessing, model compilation, and training.



### 2. CNN for MNIST Classification (`2_CNN_MNIST_Classification.ipynb`)
A more powerful Convolutional Neural Network that leverages 2D spatial data to achieve higher accuracy on the MNIST dataset.

* **Architecture**: `Conv2D` -> `MaxPooling2D` -> `Conv2D` -> `MaxPooling2D` -> `Flatten` -> `Dense`
* **Purpose**: Shows why CNNs are the standard for image-related tasks by using convolutional and pooling layers to effectively extract features.

### 3. ELM for Stock Prediction (`3_ELM_Stock_Prediction.ipynb`)
An Extreme Learning Machine used to forecast the next day's stock returns for Apple Inc. (AAPL) based on the returns of the previous 5 days.

* **Architecture**: A single-hidden-layer feedforward network with randomly assigned hidden layer weights.
* **Purpose**: Introduces a less common but extremely fast training paradigm for neural networks, applied here to a financial time-series problem.

---

## 🛠️ Technologies & Libraries

This project is built with Python 3 and relies on the following libraries:

* **TensorFlow & Keras**: For building and training the ANN and CNN models.
* **hpelm**: A Python implementation for Extreme Learning Machines.
* **scikit-learn**: For performance metrics (`accuracy_score`) and data scaling.
* **yfinance**: For downloading historical stock market data.
* **Pandas & NumPy**: For data manipulation and numerical operations.
* **Matplotlib**: For plotting results and visualizing data.

---

## ⚙️ Installation & Setup

To run these projects locally, follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone [https://coldzera630/Neural-Network-Classification-and-Forecasting.git.](https://coldzera630/Neural-Network-Classification-and-Forecasting.git)
    cd YOUR_REPOSITORY_NAME
    ```

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install the required libraries:**
    ```bash
    pip install -r requirements.txt
    ```

---

## ▶️ How to Run

The projects are contained within Jupyter Notebooks (`.ipynb` files).

1.  Ensure you have all the requirements installed.
2.  Launch Jupyter Notebook or Jupyter Lab:
    ```bash
    jupyter notebook
    ```
3.  Navigate to the cloned directory and open any of the three `.ipynb` files.
4.  You can run the cells sequentially to see the data loading, model building, training, and evaluation process for each model.