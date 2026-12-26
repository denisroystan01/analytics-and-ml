# Gesture Recognition

Deep learning video gesture classification comparing 3D CNN (`Conv3D`) and `ConvLSTM` architectures.

## Collaborators

- Denis Roystan Dalmeida
- Muddu Krishna

## Files

- [Notebook](./gesture-recognition.ipynb)
- Trained model weights: `model-00018-0.43134-0.84967-0.51665-0.80000.h5`

## Experiment Log

| Experiment | Model | Result | Decision & Explanation |
| --- | --- | --- | --- |
| 1 | Conv3D | Model not trainable (too many parameters) | Reduce image size / reduce the number of layers. |
| 2 | Conv3D | Out of Memory error | Reduce batch size / reduce neurons in the Dense layer. |
| 3 | Conv3D | Training Accuracy: 0.97, Validation Accuracy: 0.83 | Overfitting — add Dropout layers. |
| 4 | Conv3D | Training Accuracy: 0.76, Validation Accuracy: 0.71 | Overfitting reduced, but accuracy did not improve — add more layers. |
| 5 | Conv3D | Training Accuracy: 0.91, Validation Accuracy: 0.79 | Reduced network parameters via lower image resolution, filter size, and Dense neurons. Comparably strong validation accuracy. |
| 6 | ConvLSTM | Training Accuracy: 0.68, Validation Accuracy: 0.58 | Little performance improvement — explore GRU / adjusted architecture. |
| 7 | ConvLSTM | Training Accuracy: 0.86, Validation Accuracy: 0.74 | CNN-LSTM model achieved best recurrent validation accuracy of 74%. |
| **Final Model** | **Conv3D** | **Training Accuracy: 0.84, Validation Accuracy: 0.80** | **Best overall balanced result achieved.** |
