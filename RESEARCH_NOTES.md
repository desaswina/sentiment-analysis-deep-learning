# Research Notes

## Successful Findings

The experiments successfully compared Logistic Regression, CNN-BiLSTM, CNN-LSTM, and Deep CNN for Indonesian sentiment classification. Deep CNN achieved the highest reported validation accuracy of 89.21% and Macro-F1 score of 85.96%.

## Unsuccessful Findings

CNN-BiLSTM did not outperform Deep CNN. The selected Deep CNN model incorrectly classified 83 out of 500 test samples, with particular difficulty in recognizing neutral sentiments.

## Research Limitations

- The dataset has an imbalanced sentiment distribution.
- The experiments were conducted using a single random seed.
- Hyperparameter optimization was limited.
- The models did not use pretrained contextual word embeddings.
- The discrepancy between the recorded Deep CNN training history and final validation metrics requires verification.

## Future Research Directions

1. Sentiment classification using IndoBERT combined with CNN architecture.
2. Improving minority-class sentiment classification through data augmentation and imbalance-handling techniques.
3. Developing explainable deep learning models for Indonesian sentiment analysis using explainability methods.
