# Battery State Estimation Using ANN–LSTM

## Project overview

This project focuses on estimating four important battery states for electrified transportation: State of Charge (SOC), State of Health (SOH), State of Energy (SOE) and State of Function (SOF).

The project uses a hybrid Artificial Neural Network and Long Short-Term Memory (ANN–LSTM) approach to learn patterns from battery measurements.

## Objectives

- Estimate SOC, SOH, SOE and SOF using deep learning.
- Process and normalize battery measurement data.
- Train and evaluate state-specific regression models.
- Study the prediction performance using regression metrics.

## Methodology

1. Collect and preprocess battery measurement data.
2. Select relevant voltage, current and temperature features.
3. Normalize the data and prepare sequential inputs.
4. Train the ANN–LSTM models.
5. Evaluate the predicted battery states using MAE, RMSE and R².
6. Compare the predicted values with the reference values.

## Technologies used

- Python
- Jupyter Notebook
- TensorFlow / Keras
- NumPy and pandas
- Scikit-learn
- Matplotlib

## Reported results

| Battery state | R² |
|---|---:|
| SOC | 0.9628 |
| SOH | 0.7560 |
| SOE | 0.9757 |
| SOF | 0.9901 |

These are reported project results. The SOF target is derived from voltage and current, so its high R² does not independently establish battery functional capability.

## Project files

- `deep learning based project.ipynb` – model implementation.
- `results/` – reported metrics and generated figures.
- `README.md` – project documentation.

## Future improvements

- Validate the model using additional battery datasets.
- Test performance across different operating conditions.
- Improve the generalization of SOH predictions.
- Explore deployment possibilities in battery management systems.
