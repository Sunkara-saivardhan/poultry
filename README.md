# Poultry Disease Image Classification

A computer-vision prototype with a Keras model and a Flask interface for classifying poultry fecal images.

## Problem

Explore whether image classification can distinguish healthy samples from samples associated with poultry diseases.

## Tech stack

Python, TensorFlow/Keras, Flask, NumPy, Pillow

## Features

Upload an image through the Flask interface to request a classification from the local Keras model.

## Approach

The training notebook explores transfer learning with VGG16 and contains confusion-matrix and classification-report code. The Flask app loads `poultry_diseases_detection.keras` for inference. The legacy documentation links to a related [poultry disease classification project](https://github.com/Durgesh-Vaigandla/Classification-of-Poultry-Diseases).

## Run locally

Clone the repository and create a virtual environment.

```bash
git clone https://github.com/Sunkara-saivardhan/poultry.git
cd poultry
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Run from the repository root with the Keras model file available locally. Open `http://127.0.0.1:5000/`. The Flask entry point references templates that are absent from this checkout, so the web demo requires those templates. The [recorded demo](poulty%20demo.mp4) shows the intended workflow.

## Project structure

`app.py` contains Flask inference. `main.ipynb` contains training experiments. `poultry_diseases_detection.keras` is the model artifact. `requirements.txt` lists application dependencies.

## Screenshot

<!-- Add a screenshot in docs/ or assets/ and link it here. -->

_Image upload and classification result to be added._
