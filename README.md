# Machine Learning Prediction of EMI Shielding in MXene-Based Composites

*Term Project | Data Mining*

<p align="right"><strong><a href="https://www.pieas.edu.pk/">PIEAS</a></strong></p>

A term project in data driven materials modelling. It predicts the electromagnetic interference (EMI) shielding of MXene based composites from measurements collected from published studies.

## What it does

* Predicts the total shielding effectiveness (SET) and the fraction of it that comes from absorption (SEA), from a literature derived dataset of 170 samples.
* Compares several regression models with cross validation and looks at which inputs matter most, using feature importance and SHAP.

## Results

| Model | Test R² | Test MAE | 5-fold cross validation R² |
|---|---|---|---|
| Absorption fraction (Extra Trees) | 0.98 | 0.022 | 0.88 ± 0.08 |
| Total shielding effectiveness (Random Forest) | 0.60 | 10.2 dB | 0.53 ± 0.07 |

![Predicted against measured values for the two models](mxene-results.png)

## Files

| File | Contents |
|---|---|
| `CleanedMorphology.xlsx` | Dataset built from published studies |
| `CleanedMorphology.ipynb` | Data cleaning, model comparison and final models |
| `Interface.ipynb` | Prediction interface |
| `SEA_fraction_model.pkl`, `SET_model.pkl` | Saved models used by the interface |

## Run it

```bash
pip install -r requirements.txt
jupyter notebook Interface.ipynb
```

## My part

This was a team project. I was mainly responsible for data mining: collecting the shielding data from the literature.
