# News Categorization

Multinomial Naive Bayes experiment for classifying news text; includes notebooks, project documents and a serialized classifier.

## Implemented capabilities

- Implemented news text classification using Multinomial Naive Bayes.
- Included a serialized classifier and a model inspection notebook.

## Architecture / workflow

```text
News text → text preprocessing → feature representation → classifier → category
```

## Advantages and trade-offs

A classical classifier offers a lightweight baseline for news categorization.

## Repository structure

`News Categorization using Multinomial Naive Bayes with 92%accuracy.ipynb` — experiment; `joblib_check.ipynb` — model inspection; `News_categorization_joblib/` — artifact.

## Installation and usage

Open the notebooks in Jupyter with the compatible scikit-learn environment. Retrain where possible instead of loading untrusted serialized models.
