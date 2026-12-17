# Neural Network for Steel Plate Defect Recognition

A course project using a multilayer perceptron to classify steel-plate surface faults from numeric inspection measurements.

The model uses the UCI Steel Plates Faults dataset: 1,941 observations, 27 features, and seven fault categories. Inputs are measurements of detected regions rather than raw images.

## What is included

- A notebook for data preparation, standardization, model training, class-weighted training, and evaluation.
- Example confusion matrices extracted from the original notebook's saved outputs.
- A dependency list and instructions for running the notebook.

The separate hyperparameter-search notebook is not included yet. This notebook defines and trains the selected architecture directly.

## Run the notebook

Use Python 3.12 to match the original notebook's recorded Python version. From this repository's root directory:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
jupyter lab notebooks/steel-plate-defect-recognition.ipynb
```

Select the Python environment you installed the dependencies into, restart the kernel, and run the cells in order.

The first data-fetch step needs an internet connection. The notebook downloads dataset 198 through `ucimlrepo`; a local dataset file is not required.

Dependencies are currently unpinned because the original environment's exact package versions have not been supplied. Syntax checks have been completed, but this cleaned copy has not been retrained in a fresh environment.

## Model and evaluation

The network has 27 inputs, hidden layers of 256 ReLU, 64 tanh, and 32 ReLU units, and seven softmax outputs. Dropout is 0.2 after each hidden layer. Training uses Adam with a learning rate of 0.005 and categorical cross-entropy loss.

The data are split into approximately 70% training, 15% validation, and 15% testing, with class stratification. `StandardScaler` is fitted on training data only.

Two training configurations are included:

| Configuration | Maximum epochs | Batch size | Class weights |
| --- | ---: | ---: | --- |
| Standard MLP | 100 | 64 | None |
| Class-weighted MLP | 50 | 32 | Inverse-frequency weights from training labels |

Both use early stopping on validation accuracy, patience 5, and restoration of the best weights. Because batch size and maximum epochs also differ, this comparison does not isolate the effect of class weighting.

Precision, recall, F1-score, and confusion matrices describe performance by class. Results can vary between runs and runtime environments; a fixed split seed does not guarantee identical neural-network training.

## Generated outputs

The notebook creates an `outputs/` directory relative to its working directory. It saves:

- Standard and class-weighted Keras models and weights.
- Separate confusion-matrix images for the two configurations.
- `preprocessing.joblib`, containing the fitted scaler, feature order, and class-label order for later inference.

These generated files are excluded from Git. The curated images in `figures/` are retained as examples from the original saved run.

### Example: standard MLP

![Confusion matrix from the original standard MLP run](figures/confusion-matrix-standard.png)

### Example: class-weighted MLP

![Confusion matrix from the original class-weighted MLP run](figures/confusion-matrix-class-weighted.png)

## Repository preparation

This is a cleaned copy of `FinalCode.ipynb`. The architecture and training settings were retained. Preparation removed the unused Keras Tuner import and a disabled experiment block, cleared stored outputs, corrected two plot-axis labels, separated output filenames, and added preprocessing export. Original example figures were copied without rerunning training.

The accompanying report and presentation contain results from differing versions or runs. Their headline metrics should be reconciled before a single benchmark summary is added here.

## Dataset

Buscema, M., Terzi, S., and Tastle, W. (2010). *Steel Plates Faults*. UCI Machine Learning Repository. https://doi.org/10.24432/C5J88N

## Author and assistance

Joseph A. Walton, Missouri University of Science and Technology.

Generative AI assisted with drafting and editing the accompanying report and with documentation and code cleanup for this repository.
# steel-plate-defect-recognition
