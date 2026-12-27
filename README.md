# Predicting Steam Game Success with PySpark MLlib

Final project for Big Data Analysis, Palestine Ahliya University.

**Students:** Rami Mashala, Waseem Hammad  
**Instructor:** Dr. Emma Qumsiyeh

The project classifies released Steam games as successful (20,000 owners or more) or unsuccessful with Spark MLlib, and measures how the training time changes with the data size and the number of partitions.

## Files

- `BigData_Final_Project_Steam_Games.ipynb`: the main notebook
- `BigData_Repeated_Timing.ipynb`: the scalability test repeated 3 times

## Dataset

[Steam Games Dataset](https://www.kaggle.com/datasets/fronkongames/steam-games-dataset) from Kaggle. The CSV file is not included here because of its size.

## How to run

1. Download `games.csv` from Kaggle.
2. Put it in Google Drive in the folder `Colab Notebooks`.
3. Open the notebook in Google Colab and run all the cells.

## Results on the test set

| Model | Accuracy | Precision | Recall | F1 | AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.857 | 0.826 | 0.640 | 0.721 | 0.861 |
| Decision Tree | 0.862 | 0.854 | 0.633 | 0.727 | 0.868 |
| Random Forest | 0.866 | 0.875 | 0.626 | 0.730 | 0.882 |

The split is 70/30 with seed 42. The times were measured with Spark 4.3.0 on one laptop (Intel Core i7-11800H, 8 cores, 16 GB RAM).
