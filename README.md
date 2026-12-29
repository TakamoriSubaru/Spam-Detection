# Spam Detection

A machine learning classifier that labels messages as spam or not spam, with 98.0% test accuracy.

<img width="900" alt="Classifying a message in the terminal" src="https://github.com/user-attachments/assets/1d621231-4627-4b11-af93-975ec947e9da" />

## Features

- Train, evaluate and classify from the command line
- A small desktop window for pasting messages
- Shows a confidence score in the command-line version

## Results

Tested on 1,115 messages the model had not seen.

| Metric | Score |
|---|---|
| Accuracy | 98.0% |
| Spam precision | 98.5% |
| Spam recall | 86.7% |

It flagged 2 of 965 normal messages by mistake and missed 20 of 150 spam messages.

## Tech stack

Python, scikit-learn, pandas, Matplotlib, Tkinter

## Technical highlights

- **Text features.** TF-IDF on single words and word pairs feeds a Naïve Bayes model: [`train.py`](training/train.py)
- **Accuracy is not enough.** Only 13% of the messages are spam, so precision and recall are reported too.

## How to run

```bash
pip install -r requirements.txt
cd training
python train.py
python classify_email.py
```

`python app.py` opens the desktop version. `python evaluate.py` shows the confusion matrix.

## Limitations

The training data (`training/spam.csv`) is 5,572 English text messages, so long emails may be classified less reliably.

## Team

Darryl Arief Tananjaya, Muhhamad Zharfan Agustiansyah, Selvi Lukman. Made for an Artificial Intelligence course.
<!-- My contributions: add your parts here -->
