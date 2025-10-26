\## Overview

End‑to‑end ML example from the Digital Marketing Mastery Module → builds a decision‑tree classifier on the classic Iris dataset using scikit‑learn. Demonstrates the full machine learning workflow: data loading, training, prediction, evaluation, and visualization.



\## Quick start



```bash

git clone https://github.com/nattg89/iris-classifier.git

cd iris-classifier

python -m venv venv \&\& source venv/bin/activate

pip install -r requirements.txt

python src/train.py --test-size 0.2 --random-state 42





Project structure 



iris-classifier/

├── notebooks/

│   └── 78901 iris\_model\_final.ipynb     # Step-by-step notebook

├── src/

│   └── train.py                         # CLI script version

├── outputs/

│   └── confusion\_matrix.png             # Saved plot

├── requirements.txt                     # Python dependencies

├── README.md                            # Project overview

└── .gitignore                           # Standard Python ignores



Accuracy



Typical accuracy: 95–100% depending on train/test split.

Confusion matrix saved to outputs/confusion\_matrix.png.



License



This project is licensed under the MIT License — feel free to reuse and adapt.



