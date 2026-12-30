# Machine Learning for EMI Shielding in MXene Composites

A term project in data driven materials modelling. It predicts the electromagnetic interference (EMI) shielding of MXene based composites from measurements collected from published studies.

## What it does

* Predicts the total shielding effectiveness (SET) and the fraction of it that comes from absorption (SEA).
* Compares several regression models with cross validation and looks at which inputs matter most, using feature importance and SHAP.
* Offers a small web app (MXeneShieldAI) for forward prediction and inverse design.

## Files

| File | Contents |
|---|---|
| `CleanedMorphology.xlsx` | Dataset built from published studies |
| `CleanedMorphology.ipynb` | Data cleaning, model comparison and final models |
| `Interface.ipynb` | The web app |
| `SEA_fraction_model.pkl`, `SET_model.pkl` | Saved models used by the app |

## Run it

```bash
pip install -r requirements.txt
jupyter notebook Interface.ipynb
```

## My part

This was a team project. I was mainly responsible for data mining: collecting the shielding data from the literature.
