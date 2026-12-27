# Can a Model Tell When It's Unsure? Uncertainty for Hydration Free Energy Prediction

A small learning project on predicting hydration free energies of small molecules with machine learning, and checking whether the model's uncertainty tells us which predictions to distrust. It is inspired by work on combining AI with physics-based simulation in drug discovery, including Dr. Agastya Bhati's research at IIT Madras. It is a **simplified toy version**, not a reproduction of any paper and not a physics workflow.

## The idea
In AI-assisted drug discovery, a fast model can screen many molecules, while accurate physics-based calculations are expensive and are best saved for the cases where the model is least reliable. This project tests the first half of that idea: if we flag the molecules the model is most uncertain about, are those really the ones it gets wrong?

## Data
The SAMPL / FreeSolv hydration free energy dataset (642 small molecules) from DeepChem. Columns used: `smiles` (the molecule), `expt` (experimental value). The dataset also has a `calc` column.

## What I did
- Converted each molecule into features using RDKit: a 1024-bit Morgan fingerprint plus 5 simple descriptors (molecular weight, logP, TPSA, hydrogen-bond donors and acceptors).
- Trained a Random Forest regressor (200 trees) on 80% of the molecules and tested on the remaining 20%.
- Used the **spread (standard deviation) of the predictions across the individual trees** as the uncertainty estimate.
- Flagged the 20% of test molecules with the highest uncertainty and compared error on flagged vs non-flagged molecules.
- Repeated with 5 different random splits.

## Results
<img width="1089" height="390" alt="results_ml" src="https://github.com/user-attachments/assets/6a5048ad-f337-4aaa-99d2-25da1e4d1a69" />


Mean over 5 random splits:

| Measure | Value |
|---|---|
| RMSE, all test molecules | 1.26 |
| RMSE, 80% most confident | 0.92 |
| RMSE, 20% flagged as uncertain | 2.11 |
| Spearman correlation (uncertainty vs error) | 0.48 |

- Error was higher on the flagged molecules than on the confident ones in every one of the 5 splits (flagged 1.83 to 2.34 vs confident 0.78 to 1.12).
- In the plotted split, error rose steadily across the four uncertainty groups, from about 0.4 in the lowest to about 1.8 in the highest.
- The correlation between uncertainty and error was moderate (0.38 to 0.58 across splits), so the uncertainty is a useful signal but not a perfect one. For example, the plot shows at least one molecule with a large error that the model was only moderately uncertain about.
- For context, the dataset's own `calc` column had an RMSE of 1.54 against experiment. This is **not a fair comparison** with my model's 1.26, because it is computed over all 642 molecules while my number is from held-out test splits, and I have not checked exactly how the `calc` values were produced.

## Limitations
- Random train/test splits can place very similar molecules in both sets, so the accuracy is probably optimistic. A split by molecular scaffold would be a harder, more realistic test.
- Small dataset (642 molecules) and only 5 splits.
- Tree-to-tree spread is a crude uncertainty estimate, and I did not compare it with other methods or calibrate it.
- The 20% flagging threshold was chosen by hand, and I did not tune the model.
- This project involves no physics-based simulation. It only tests whether the model's uncertainty can point to the cases where one would be needed.

## How to run
Open the notebook in Google Colab and run all cells. The first cell installs RDKit. Runtime is a few minutes.
