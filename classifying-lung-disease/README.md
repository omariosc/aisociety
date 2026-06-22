# Classifying Lung Disease

## Overview

An image-classification project that distinguishes **healthy** from **diseased**
lungs from medical images. It includes a trained model, a browser-based demo,
and a step-by-step tutorial, originally produced as AI Society project material.

## Structure

| Path | Contents |
| --- | --- |
| `index.html` | Browser demo entry point |
| `Exported Model/` | Trained Teachable Machine / Keras model (`keras_model.h5`, `labels.txt`) |
| `Extension/` | Browser-extension demo |
| `tutorial/` | Notebooks and walkthrough materials |

See `README.original.md` for the original repository README.

## Tech

Jupyter notebooks (Python), Keras/TensorFlow, and HTML/JavaScript for the demo.

> **Archive note:** The `TRAIN/` and `TEST/` image datasets (~65 MB of JPEGs,
> `disease`/`healthy` classes) were removed to keep the archive within size
> limits. They can be re-downloaded from the original lung-imaging source to
> reproduce training.

*Part of [Omar Choudhry's](https://github.com/omariosc) work archive.*
