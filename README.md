# Handwritten Digit Recognition

A small Streamlit application that removes image noise, binarizes a scanned image, segments connected digit regions, and classifies each region with a convolutional neural network trained on MNIST.

## Run on Windows

1. Install Python 3.10 or 3.11 and make sure the Python launcher is available.
2. Open PowerShell in this project folder.
3. Install dependencies: `py -m pip install -r requirements.txt`
4. Train the model (downloads MNIST the first time): `py train.py`
5. Start the application: `py -m streamlit run app.py`
6. Open the local address Streamlit prints and upload a PNG or JPEG scan.

The trained model is saved under `models/` and is not included in the project. The app currently recognizes digits 0–9. EMNIST can be added later for letters and mixed alphanumeric forms. Segmentation uses connected components, so touching digits may be combined and may need a clearer scan or a future form-specific segmentation step.
