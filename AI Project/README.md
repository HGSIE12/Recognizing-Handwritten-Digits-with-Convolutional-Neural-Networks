# Handwritten Digit Recognition

This project trains, evaluates, and uses a CNN for handwritten digit recognition with the Kaggle Digit Recognizer dataset.

## Project Structure

```text
project/
+-- data/
|   +-- train.csv
|   +-- test.csv
+-- images/
+-- notebooks/
|   +-- 01_train.ipynb
+-- models/
|   +-- mnist_cnn.h5
+-- src/
|   +-- train.py
|   +-- evaluate.py
|   +-- predict.py
|   +-- preprocess.py
|   +-- model.py
+-- reports/
+-- requirements.txt
+-- README.md
```

## Environment

Use Python 3.10 or 3.11. TensorFlow 2.16.1 is pinned because it works with modern `tf.keras` APIs and `.keras` model saving/loading.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If VS Code asks for an interpreter, select the Python executable inside `.venv`.

## Data

Place Kaggle files here:

```text
data/train.csv
data/test.csv
```

`train.csv` is used for training, validation, and a held-out test split. Kaggle's `test.csv` does not contain labels, so it is not used for accuracy evaluation.

## Train

```powershell
python -m src.train
```

Optional arguments:

```powershell
python -m src.train --epochs 30 --batch-size 128 --model-path models/mnist_cnn.h5
```

The trained model is saved to `models/mnist_cnn.h5`.

## Evaluate

```powershell
python -m src.evaluate
```

This evaluates the saved model on the reproducible held-out test split from `data/train.csv`.

Outputs:

```text
reports/classification_report.txt
reports/confusion_matrix.png
```

## Predict One Image

Put the image you want to test inside the `images/` folder first.

```powershell
python -m src.predict "images\digit_image.png"
```

Optional model path:

```powershell
python -m src.predict "images\digit_image.png" --model-path models/mnist_cnn.h5
```

The script converts the image to grayscale, resizes it to 28x28, normalizes pixels to 0-1, inverts light-background images when needed, and prints the predicted digit with confidence.

## Notes

- Random seeds are set for NumPy and TensorFlow.
- The code uses modern `tf.keras` APIs only.
- Models are saved and loaded with the native `.keras` format.
- Errors are raised for missing files, invalid images, invalid labels, and shape mismatches.
