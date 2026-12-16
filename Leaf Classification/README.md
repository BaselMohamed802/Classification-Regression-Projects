# Species Classification Project

## Project Overview
A deep learning project for multi-class species classification using neural networks. This project implements a Keras/TensorFlow model to classify species based on morphological features including margin, shape, and texture characteristics.

## Dataset
The dataset contains 64 margin features, 64 shape features, and 64 texture features for each sample, totaling 192 features per observation. The target variable represents different species classes.

### Dataset Structure
- **Features**: 192 numerical features (margin1-64, shape1-64, texture1-64)
- **Target**: Species classification (multiple classes)
- **Classes**: 99 unique leaf classes

## Models Architecture
The project uses two deep neural networks with the following architecture:

![The first Neural Network Summary](https://github.com/RattleBrattle/Leaf-Classification-using-Keras-Simple-NN/blob/main/Code%20Images/First%20Neural%20Network%20Summary.png?raw=true)

![The second Neural Network Summary](https://github.com/RattleBrattle/Leaf-Classification-using-Keras-Simple-NN/blob/main/Code%20Images/Simple%20Network%20Summary.png?raw=true)


### Key Features
- **Batch Normalization**: For stable training
- **Dropout Layers**: To prevent overfitting
- **Early Stopping**: To avoid overtraining
- **Learning Rate Scheduling**: Adaptive learning rate reduction
- **Class Weight Handling**: For imbalanced datasets

## Installation & Requirements

### Prerequisites
- Python 3.7+
- TensorFlow 2.x
- scikit-learn
- pandas, numpy, matplotlib, seaborn

### Installation
```bash
# Clone the repository
git clone https://github.com/yourusername/species-classification.git
cd species-classification

# Install requirements
pip install -r requirements.txt
```

### Required Packages
Create a `requirements.txt` file with:
```
tensorflow>=2.8.0
scikit-learn>=1.0.0
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.5.0
seaborn>=0.11.0
```

## Results

### Model 2 Performance

![Model 2 Evaluation](https://github.com/RattleBrattle/Leaf-Classification-using-Keras-Simple-NN/blob/main/Code%20Images/Second%20Neural%20Network%20Evaluation.png?raw=true)

### Visualizations
The project generates several visualizations:

![First Model's History plot](https://github.com/RattleBrattle/Leaf-Classification-using-Keras-Simple-NN/blob/main/Visualizations/Plot%20of%20Training%20History%20(NN1).png?raw=true)

![Second Model's History plot](https://github.com/RattleBrattle/Leaf-Classification-using-Keras-Simple-NN/blob/main/Visualizations/Plot%20of%20Training%20History%20(NN2).png?raw=true)

## Key Features

### Data Preprocessing
- Automatic feature scaling (StandardScaler)
- Label encoding for multi-class classification
- Train-validation-test split with stratification
- Handling of class imbalance

### Model Training
- Customizable neural network architecture
- Comprehensive callbacks (early stopping, LR reduction)
- Batch training with configurable batch size
- Model checkpointing

### Evaluation
- Multiple metrics (accuracy, precision, recall, F1)
- Cross-validation support
- Permutation feature importance
- Detailed classification reports

## License
This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.

## Acknowledgments
- Dataset provided by Kaggle
- Built with TensorFlow and Keras

## Contact
Basel Mohamed Mostafa Sayed - baselmohamed802@gmail.com
