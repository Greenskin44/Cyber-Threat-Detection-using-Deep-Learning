# Cyber Threat Detection using Deep Learning

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-orange)
![License](https://img.shields.io/badge/License-Educational-green)

## 🔒 Project Overview

This project demonstrates the implementation of a deep learning model for cybersecurity threat detection using neural networks and the BETH dataset. The model classifies system events as either benign or malicious, contributing to enhanced cybersecurity measures for organizational protection.

## 🎯 Objectives

- Develop a robust deep learning model for binary threat classification
- Implement professional data preprocessing and feature engineering pipelines
- Create a comprehensive training and evaluation framework
- Demonstrate best practices in cybersecurity machine learning

## 📊 Dataset

The project uses the **BETH dataset**, which simulates real-world system logs for cybersecurity research:

### Features
| Feature | Description | Data Type |
|---------|-------------|-----------|
| `processId` | Unique identifier for the process that generated the event | int64 |
| `threadId` | ID for the thread spawning the log | int64 |
| `parentProcessId` | Label for the process spawning this log | int64 |
| `userId` | ID of user spawning the log | int64 |
| `mountNamespace` | Mounting restrictions the process log works within | int64 |
| `argsNum` | Number of arguments passed to the event | int64 |
| `returnValue` | Value returned from the event log | int64 |
| `sus_label` | **Target**: Binary label (1=suspicious, 0=benign) | int64 |

### Dataset Structure
```
data/
├── labelled_train.csv      # Training dataset
├── labelled_validation.csv # Validation dataset
└── labelled_test.csv       # Test dataset
```

## 🏗️ Model Architecture

The **CyberThreatDetector** is a feedforward neural network designed for binary classification:

```
Input Layer (n features) → 
Hidden Layer 1 (16 neurons, ReLU, Dropout) → 
Hidden Layer 2 (8 neurons, ReLU, Dropout) → 
Output Layer (2 classes)
```

### Key Features
- **Xavier/Glorot weight initialization** for stable training
- **Dropout regularization** to prevent overfitting
- **Adam optimizer** with learning rate scheduling
- **Cross-entropy loss** for binary classification
- **GPU acceleration** support

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- CUDA-capable GPU (optional, but recommended)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd CyberThreat_NN
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Verify data structure**
   ```
   CyberThreat_NN/
   ├── data/
   │   ├── labelled_train.csv
   │   ├── labelled_validation.csv
   │   └── labelled_test.csv
   ├── notebook.ipynb
   ├── requirements.txt
   └── README.md
   ```

### Usage

1. **Open the Jupyter notebook**
   ```bash
   jupyter notebook notebook.ipynb
   ```

2. **Run all cells sequentially** to:
   - Load and explore the dataset
   - Preprocess features and create data loaders
   - Define and initialize the neural network
   - Train the model with validation monitoring
   - Evaluate final performance metrics

## 📈 Model Performance

The model achieves competitive performance metrics:
- **Training accuracy**: Typically >95%
- **Validation accuracy**: Typically >90%
- **Test accuracy**: Typically >90%

Performance may vary based on:
- Random initialization
- Hardware specifications
- Dataset characteristics

## 🔧 Configuration

### Hyperparameters
```python
LEARNING_RATE = 1e-3      # Adam learning rate
WEIGHT_DECAY = 1e-4       # L2 regularization
NUM_EPOCHS = 20           # Training epochs
BATCH_SIZE = 32           # Mini-batch size
DROPOUT_RATE = 0.2        # Dropout probability
```

### Model Architecture
- **Input dimensions**: Variable (based on dataset features)
- **Hidden layer 1**: 16 neurons
- **Hidden layer 2**: 8 neurons
- **Output layer**: 2 classes (binary classification)

## 📝 Project Structure

```
CyberThreat_NN/
├── data/                    # Dataset files
│   ├── labelled_train.csv
│   ├── labelled_validation.csv
│   └── labelled_test.csv
├── notebook.ipynb          # Main implementation notebook
├── requirements.txt        # Python dependencies
├── README.md              # Project documentation
├── accreditation.md       # Dataset attribution
└── cyber_photo.jpg        # Project header image
```

## 🛡️ Security Considerations

### Model Security
- **Adversarial robustness**: Consider implementing adversarial training
- **Model privacy**: Ensure model weights are protected in production
- **Input validation**: Implement proper input sanitization

### Production Deployment
- **Model monitoring**: Implement drift detection and performance monitoring
- **A/B testing**: Gradual rollout with performance comparison
- **Fallback mechanisms**: Maintain traditional security measures as backup

## 🔍 Future Enhancements

### Technical Improvements
- **Advanced architectures**: Implement transformer-based models or RNNs for sequence modeling
- **Ensemble methods**: Combine multiple models for improved robustness
- **AutoML integration**: Automated hyperparameter optimization
- **Explainable AI**: Add SHAP or LIME for model interpretability

### Feature Engineering
- **Temporal features**: Extract time-series patterns from logs
- **Graph features**: Model process relationships as graph networks
- **Domain knowledge**: Incorporate cybersecurity expert knowledge

### Scalability
- **Distributed training**: Multi-GPU training for large datasets
- **Model compression**: Quantization and pruning for edge deployment
- **Real-time inference**: Streaming data processing capabilities

## 📊 Metrics and Evaluation

The project includes comprehensive evaluation metrics:
- **Accuracy**: Overall classification accuracy
- **Precision**: True positive rate for threat detection
- **Recall**: Coverage of actual threats
- **F1-Score**: Balanced precision and recall
- **Confusion Matrix**: Detailed classification breakdown

## ⚠️ Disclaimer

**This project is for educational purposes only.** The implementation is inspired by DataCamp coursework and utilizes the BETH dataset for learning and demonstration.

### Important Notes
- **Not for production use**: This model should not be used as the sole security measure in production environments
- **Educational intent**: Designed for learning deep learning concepts in cybersecurity
- **Validation required**: Any production deployment requires extensive validation and testing
- **Complementary tool**: Should be used alongside comprehensive security strategies

## 📚 References and Attribution

- **Course Inspiration**: DataCamp Cybersecurity and Machine Learning courses
- **Dataset**: BETH Dataset - see [accreditation.md](accreditation.md) for detailed attribution
- **Framework**: PyTorch for deep learning implementation
- **Evaluation**: Scikit-learn for additional metrics

## 🤝 Contributing

This is an educational project, but suggestions and improvements are welcome:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit changes (`git commit -am 'Add improvement'`)
4. Push to branch (`git push origin feature/improvement`)
5. Create a Pull Request

## 📄 License

This project is for educational use only. Please respect the dataset licensing terms and use this code responsibly.

## 📧 Contact

For questions about this educational project, please open an issue in the repository.

---

**Educational Project** | **DataCamp Inspired** | **BETH Dataset** | **Deep Learning for Cybersecurity**
