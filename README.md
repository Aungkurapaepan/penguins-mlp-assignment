# Penguins MLP assignment (PyTorch)

Two MLPs in PyTorch on the Palmer Penguins data: **Part A** regression (predict body mass) and **Part B** multiclass classification (predict species, one-hot target). Built for the course exam "MLP with PyTorch" in Google Colab.

- Notebook (saved with real Colab outputs, 0 errors): [`penguins_mlp_assignment_v3.ipynb`](penguins_mlp_assignment_v3.ipynb)
- Data: [`penguins.csv`](penguins.csv) (344 rows; 2 rows have no measurements, so 342 are used)
- Original dataset on Kaggle: https://www.kaggle.com/datasets/parulpandey/palmer-archipelago-antarctica-penguin-data (CC0). The CSV here is the seaborn-data copy of the same penguins.
- Colab link: https://colab.research.google.com/drive/1gCXdwtbC4INbvd3unOOUXf-XWSjK8r51

## Run it yourself
1. Open the notebook in Colab (or upload it from this repo).
2. Put `penguins.csv` in Google Drive at `Colab Notebooks/penguins.csv` (the notebook reads `/content/drive/MyDrive/Colab Notebooks/penguins.csv`). If the file is missing, the notebook downloads a backup copy by itself.
3. Runtime > Restart session and run all. Seed 42, CPU, so the numbers repeat.

## Results (test set, 69 penguins)
| Part | Baseline | Best experiment |
|---|---|---|
| A: body mass (RMSE, R²) | 303 g, 0.859 | 300 g, 0.862 (Tanh) |
| B: species (accuracy) | 100.00 % | 100.00 % (98.55 % with learning rate 0.01) |

Section 7.1 adds species, island and sex to Part A: RMSE 303.2 g to 283.6 g.
