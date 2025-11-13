## Sentiment Analyzer (Text-based) 

Small demo project that classifies short text as positive or negative.
This repository contains a lightweight training script that builds a
TF-IDF + LogisticRegression pipeline (trained on the NLTK movie_reviews
corpus), a Flask-based web UI, and templates to interactively analyze
sentences.

## Repository structure

- `app.py` - Flask app that serves the UI and performs predictions using the trained pipeline `sentiment_model.pkl`.
- `train_model.py` - Training script that downloads NLTK data (first run), trains the model and saves `sentiment_model.pkl`.
- `requirements.txt` - Python dependencies for the project.
- `templates/index.html` - Simple web UI for entering sentences and showing results.
- `sentiment_model.pkl` - (generated) saved scikit-learn Pipeline after running `train_model.py`.

## Quick start (Windows cmd.exe)

1. Create and activate a virtual environment (recommended):

```cmd
python -m venv venv
venv\Scripts\activate
```

2. Install dependencies:

```cmd
pip install -r requirements.txt
```

3. Train the model (first run will download NLTK corpora):

```cmd
python train_model.py
```

This trains a TF-IDF + LogisticRegression pipeline on the NLTK
`movie_reviews` corpus and writes `sentiment_model.pkl` to the project
root. Expect the training step to take ~30–90s depending on your CPU.

4. Run the Flask app:

```cmd
python app.py
```

Open http://127.0.0.1:5000 in your browser to access the web UI.

## Usage notes

- The web UI accepts free-form text in the textarea and reports a
  mapped label (`positive`, `negative`, `neutral`, or `unknown`).
- Very short inputs (less than 2 words) are treated as `neutral` to
  avoid surprising labels for single-word greetings like "hey".
- If the model file `sentiment_model.pkl` is missing, the UI will show
  a friendly message instructing you to run `train_model.py`.

## Troubleshooting

- Missing NLTK data: `train_model.py` attempts to download the required
  NLTK packages (`movie_reviews`, `wordnet`, `omw-1.4`) are automatically
  if they are not found on your machine. Ensure you have an internet
  connection for the first run.
- If `app.py` fails to start due to a missing model, run the training
  script first. If training fails due to missing packages, re-check
  `requirements.txt` and install:

```cmd
pip install numpy pandas scikit-learn nltk flask
```

- If you plan to deploy this app, don't use the built-in Flask server
  in production. Use a production WSGI server (Gunicorn, uWSGI) and
  configure a reverse proxy (NGINX).

## Development notes and next steps

- The current model is trained on NLTK `movie_reviews` (binary
  classification). If you want a true `neutral` class, you'll need a
  dataset that includes neutral labels and retrain for three-way
  classification.
- Potential improvements:
  - Add better preprocessing (lemmatization, contraction handling).
  - Replace LogisticRegression with a faster/robust classifier for
    short text (e.g., ComplementNB for TF-IDF features).
  - Add tests for the Flask endpoints and model loading.

## License

This repository is provided for educational/demonstration purposes.

---
If you want, I can also add a small `Makefile`/`ps1` helper to automate
setup + training, or push the current branch to your GitHub remote.
