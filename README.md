# Predicting flight arrival delays at take-off

Coursework for CMP6202 Artificial Intelligence and Machine Learning, Birmingham City University (2026–2027).

The project predicts, at the moment a flight takes off from New York (JFK, LGA or EWR), whether it will arrive 15 minutes or more late. It compares a Decision Tree, a Support Vector Machine and a Random Forest.

## Files

| File | Contents |
|---|---|
| `CMP6202_Flight_Delay_Prediction.ipynb` | All the code, from loading the data to the final results |
| `train_set.csv`, `test_set.csv` | The 4,000 training flights and 1,000 test flights used in the report |
| `test_results.csv` | Scores of every model on the test set |

## Dataset

- **Source:** `nycflights13`, all 336,776 flights scheduled to leave New York City in 2013, plus hourly weather. The full dataset is not stored here because of its size; the notebook downloads it.
- **Link:** https://pypi.org/project/nycflights13/
- **Licence:** CC0 (Public Domain)

## How to run the code

### Google Colab (recommended)
1. Open the notebook in Google Colab.
2. Select **Runtime > Run all**. The first code cell installs the packages that may be missing.
3. Allow access to Google Drive when asked. Results are saved in `MyDrive/CMP6202/coursework_outputs`. Without this access, they are saved in the current folder instead.

### On your own computer
1. Install Python 3 and the libraries:
   ```
   pip install notebook nycflights13 "setuptools<81" numpy pandas matplotlib seaborn scikit-learn imbalanced-learn
   ```
2. Open the notebook with `jupyter notebook` and run all cells. Results are saved in `./coursework_outputs`.

`setuptools<81` is needed because `nycflights13` imports a module (`pkg_resources`) that newer versions no longer include.

Tested with Python 3.13 and scikit-learn 1.9 and 1.10. The full run takes a few minutes at most. All random steps use `random_state=42`, so the results are the same each time.

## Main result

| Model (1,000 test flights) | F1 | ROC-AUC |
|---|---|---|
| Rule: departure delay of 15 minutes or more | 0.749 | 0.880 |
| Decision Tree (tuned) | 0.754 | 0.876 |
| SVM (tuned) | 0.739 | 0.895 |
| Random Forest (tuned, final model) | 0.765 | 0.904 |

## Acknowledgements

- The notebook structure is adapted from the CMP6202 lab notebooks (Weeks 3, 4, 7 and 8).
- A generative AI tool (Claude, Anthropic) helped to draft the code, the written interpretations and this README. See section 1.3 of the report.
