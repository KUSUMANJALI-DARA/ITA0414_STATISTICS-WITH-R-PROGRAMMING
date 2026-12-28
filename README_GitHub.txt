# ITA04 – Statistics with R Programming Lab

This folder contains 21 separate experiment write-ups and matching `.R` scripts.

## Folder contents
- `Experiment_01.docx` through `Experiment_21.docx`: individual lab records with AIM, procedure/algorithm, R code, sample input, sample output/result, screenshot placeholder, and result.
- `Exp_01.R` through `Exp_21.R`: runnable R scripts.

## RStudio workflow
1. Open RStudio and open the required `Exp_XX.R` file.
2. Run the full script (Ctrl+A, then Ctrl+Enter, or click Source).
3. Confirm output in Console and graphics in Plots.
4. Take a real screenshot with the script and output visible. Use Windows Snipping Tool (`Win+Shift+S`).
5. Insert the screenshot into the matching Word document and save it.
6. Upload the `.R`, completed `.docx`, and screenshot to GitHub.

## Suggested GitHub structure
ITA04-R-Programming-Lab/
  Experiment_01/
    Exp_01.R
    Experiment_01.docx
    Exp_01_Screenshot.png
  ...
  Experiment_21/

## Notes
- Experiment 12 and 14 use `reshape2`; install once with `install.packages("reshape2")`.
- Experiment 21 uses `nnet`; install once with `install.packages("nnet")`.
- Experiment 17 uses the base R `Titanic` aggregate dataset, which has no Age column. The code clearly uses simulated demonstration ages for the histogram. Replace them with passenger-level age data if your instructor supplied a Titanic passenger CSV.
- Experiment 19 uses illustrative synthetic advertising data because `advertising` is not a base R dataset. Replace with the instructor's provided data if available.
- Some outputs (random values, model metrics, plots) may differ if data or random seeds are changed.
