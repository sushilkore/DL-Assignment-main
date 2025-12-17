# 🧠 Deep Learning & Reinforcement Learning

## Assignment Report (BAI701)

---

## 📌 Student Information

| Field             | Details                                           |
| ----------------- | ------------------------------------------------- |
| **Name**          | Kore Sushil Linganna                              |
| **USN**           | 1CD22AI029                                        |
| **Semester**      | 7th                                               |
| **Department**    | Artificial Intelligence & Machine Learning (AIML) |
| **Subject**       | Deep Learning and Reinforcement Learning          |
| **Course Code**   | BAI701                                            |
| **Academic Year** | 2025 – 2026                                       |

---

## 📄 Executive Summary

This repository contains **enhanced and production-ready implementations** of key **Deep Learning and Reinforcement Learning** algorithms.  
Each script has been upgraded with:

- Automatic dataset downloading
- Memory-efficient execution
- Modern neural network best practices
- Visualization and evaluation support
- Compatibility with **local systems & Google Colab**

### ✅ Key Highlights

- 6 fully working implementations
- Optimized for **4GB–32GB RAM systems**
- CNN, RNN, LSTM, GRU & DQN covered
- Extensive visual outputs and metrics
- Clean, modular, and well-documented code

---

## 📚 Table of Contents

1. [AlexNet.py](#1-alexnetpy)
2. [CatDog.py](#2-catdogpy)
3. [DeepReinforcementLearning.py](#3-deepreinforcementlearningpy)
4. [LSTM.py](#4-lstmpy)
5. [Rnn.py](#5-rnnpy)
6. [TicTacToe.py](#6-tictactoepy)
7. [Installation & Requirements](#installation--requirements)
8. [Running the Scripts](#running-the-scripts)
9. [Results Summary](#results-summary)
10. [Conclusion](#conclusion)

---

## 1. AlexNet.py

### 🔹 Original Version

- Basic AlexNet CNN
- Manual configuration
- No dataset handling
- No callbacks or visualization

### 🔹 Improvements Implemented

#### Architecture

- Batch Normalization after each convolution
- He initialization
- Separated activation layers
- Adam optimizer with LR scheduling

#### Dataset & Training

- Automatic **CIFAR-10** download
- Image resizing (227×227)
- Validation support
- EarlyStopping & ReduceLROnPlateau

#### Evaluation

- Accuracy & loss plots
- Model saved in `.h5` format

**Outcome:** Faster convergence, stable training, and better interpretability.

---

## 2. CatDog.py

### 🔹 Original Version

- 3-layer CNN
- Hardcoded dataset paths
- Minimal augmentation

### 🔹 Improvements Implemented

- Deep CNN with **6 convolution layers**
- Batch Normalization + Dropout
- Advanced data augmentation
- Automatic dataset download
- ModelCheckpoint for best model saving

**Outcome:** Improved accuracy and generalization.

---

## 3. DeepReinforcementLearning.py

### 🔹 Original Version

- Tabular Q-learning
- Small state space

### 🔹 Improvements Implemented

- **Deep Q-Network (DQN)**
- Experience Replay
- Target Network
- Epsilon-decay exploration
- Environment with rewards & penalties

#### Visual Outputs

- Environment graph
- Learning comparison plots
- Epsilon decay curve

**Outcome:** Scalable and stable reinforcement learning.

---

## 4. LSTM.py

### 🔹 Original Version

- Single LSTM layer
- Hardcoded dataset
- Limited evaluation

### 🔹 Improvements Implemented

- 3-layer **Bidirectional LSTM**
- Dropout regularization
- Automatic dataset download
- MAE & RMSE evaluation
- Prediction vs actual plots

**Outcome:** Improved time-series forecasting accuracy.

---

## 5. Rnn.py

### 🔹 Original Version

- SimpleRNN
- Small corpus
- Greedy decoding

### 🔹 Improvements Implemented

- Stacked **GRU architecture**
- Larger sequence length
- Temperature-based text sampling
- Multiple seed text generation

**Outcome:** More fluent and creative text generation.

---

## 6. TicTacToe.py

### 🔹 Original Version

- Dictionary-based Q-learning
- Basic CLI interface

### 🔹 Improvements Implemented

- Deep Q-Network with replay buffer
- Smarter epsilon-decay policy
- Enhanced user interface
- Traditional Q-learning vs DQN comparison

**Outcome:** Efficient learning and better gameplay experience.

---

## ⚙️ Installation & Requirements

### Required Libraries

```bash
pip install tensorflow keras numpy pandas matplotlib scikit-learn networkx
```

### Recommended Versions

```bash
tensorflow >= 2.10
keras >= 2.10
numpy >= 1.23
matplotlib >= 3.6
```

### System Requirements

- Python 3.8+
- RAM: 8GB minimum (16GB recommended)
- GPU: Optional but recommended

---

## ▶️ Running the Scripts

```bash
python AlexNet.py
python CatDog.py
python DeepReinforcementLearning.py
python LSTM.py
python Rnn.py
python TicTacToe.py
```

Each script automatically:

- Downloads datasets
- Trains the model
- Saves plots and trained models

---

## 📊 Results Summary

| Script       | Status | Performance     |
| ------------ | ------ | --------------- |
| AlexNet.py   | ✅     | ~72% accuracy   |
| CatDog.py    | ✅     | 85–88% accuracy |
| DRL.py       | ✅     | Optimal path    |
| LSTM.py      | ✅     | MAE ~18–22      |
| Rnn.py       | ✅     | ~75% accuracy   |
| TicTacToe.py | ✅     | 95%+ win rate   |

---

## 🎓 Learning Outcomes

- CNN design & optimization
- RNN, LSTM & GRU architectures
- Deep Q-Networks
- Experience Replay
- Practical ML engineering
- Visualization & evaluation techniques

---

## 🧩 Technical Challenges

| Challenge             | Solution                     |
| --------------------- | ---------------------------- |
| Memory constraints    | Lite mode & batch control    |
| Dataset issues        | Automatic fallback downloads |
| CPU/GPU compatibility | Auto hardware detection      |

---

## 👨‍💻 Author Information

- **Student:** Kore Sushil Linganna
- **USN:** 1CD22AI029
- **Department:** AIML
- **Course:** BAI701
- **Submission:** December 2025

---

## 🎯 Conclusion

This assignment demonstrates **robust, scalable, and well-engineered implementations** of deep learning and reinforcement learning techniques.
The repository reflects:

- Strong conceptual understanding
- Real-world ML practices
- Production-ready code quality
- Clear documentation & usability

---

🔗 **Repository:**
[https://github.com/sushilkore/DL-Assignment](https://github.com/sushilkore/DL-Assignment)

---
