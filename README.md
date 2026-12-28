# sentiment-analysis-deep-learning
Sentiment Analysis Using CNN, BiLSTM, and Deep Learning Models
# Sentiment Analysis Using Deep Learning

## Project Description

This project focuses on sentiment classification using Deep Learning and Machine Learning approaches. The experiments compare four models to identify the best-performing architecture for sentiment analysis.

## Models

Four experiments were conducted:

1. Logistic Regression (Baseline)
2. CNN-BiLSTM
3. CNN-LSTM
4. Deep CNN

## Dataset

The dataset consists of text samples classified into three sentiment categories:

- Negative
- Neutral
- Positive

## Experimental Results

The models were evaluated using Accuracy, Precision, Recall, and Macro-F1.

| Model | Validation Accuracy | Validation Macro-F1 |
|---|---:|---:|
| Deep CNN | 89.21% | 85.96% |
| CNN-BiLSTM | 87.70% | 84.36% |
| Logistic Regression | 87.54% | 83.77% |
| CNN-LSTM | 83.49% | 78.40% |

Deep CNN achieved the highest validation performance among the four experiments.

## Testing Results

The selected Deep CNN model achieved:

- Test Accuracy: 83.40%
- Test Macro-F1: 79.00%

## Tools and Technologies

- Python
- Google Colab
- TensorFlow / Keras
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Repository Structure

- `notebooks/`: Experimental notebooks.
- `results/`: Evaluation results and visualizations.
- `documentation/`: Research documentation.

## Author

[Ratu Alit Desaswina]

## Conclusion

The experimental results indicate that Deep CNN achieved the highest validation Macro-F1 among the evaluated models. However, its testing performance indicates that further improvements in generalization are still needed.
