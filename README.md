# News Categorization

Multinomial Naive Bayes experiment for classifying news text; includes notebooks, project documents and a serialized classifier.

**Status:** ML experiment.

## Problem and approach

A classical text classifier provides an interpretable baseline for news routing and categorization.

## Architecture / workflow

```text
News text → text preprocessing → feature representation → classifier → category
```

## Advantages and trade-offs

A classical text classifier provides an interpretable baseline for news routing and categorization. The historical notebook filename reports 92% accuracy; the dataset split and result have not been independently reproduced.

## Repository structure

`News Categorization using Multinomial Naive Bayes with 92%accuracy.ipynb` — experiment; `joblib_check.ipynb` — model inspection; `News_categorization_joblib/` — artifact.

## Installation and usage

Open the notebooks in Jupyter with the compatible scikit-learn environment. Retrain where possible instead of loading untrusted serialized models.

## Testing and benchmarks

The historical notebook filename reports 92% accuracy; the dataset split and result have not been independently reproduced.

## License

No explicit license file was identified in the repository root. Public visibility does not establish permission to reuse the code.
