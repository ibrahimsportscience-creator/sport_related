# Martial Arts Technique Classification Using Biomechanical Data

Could biomechanics tell us whether a kick, chop or grapple is executed at a beginner, intermediate or advanced level? This project explores that question with K-means clustering and Random Forest classifiers.

## Data

[Martial Arts Training Biomechanics Data](https://www.kaggle.com/datasets/zara2099/martial-arts-training-biomechanics-data) from Kaggle: 4,000 rows, 11 columns and no missing values.

| Variables | Description |
|---|---|
| Joint angles | Knee and elbow |
| Angular velocities | Knee and elbow |
| Stability | Centre of mass stability |
| Force distribution | Left and right arms and legs |
| `technique_type` | Kick, Chop or Grapple (about one third each) |
| `performance_level` | Intermediate (64%), Advanced (23%), Beginner (13%) |

## Approach

1. **Exploration:** box plots and histograms. Joint angles, angular velocities and stability increased with performance level, with stability showing the clearest separation. Force distribution looked similar across levels.
2. **Feature selection:** the four force variables weren't selected, leaving five features.
3. **Clustering:** K-means (k = 3) on all techniques together and on each one separately.
4. **Classification:** a separate Random Forest for each technique, with a stratified 80/20 train/test split.
5. **Tuning:** grid search, then randomised search (150 combinations, 5-fold cross-validation, scored on macro F1).

## Results

### Clustering

Silhouette scores were low (about 0.14 to 0.15), so the clusters overlap heavily and do not form distinct groups. They still partly followed skill level, most clearly for chops: one cluster held 81% of advanced chops and another held 66% of beginner chops.

### Random Forest Classification

Test set results:
 
```text
Kick
               precision    recall  f1-score
 
      Advanced      0.93      0.85      0.89
      Beginner      1.00      0.79      0.89
  Intermediate      0.91      0.98      0.94
 
      accuracy                          0.92
     macro avg      0.95      0.87      0.90
  weighted avg      0.93      0.92      0.92
 
Chop
               precision    recall  f1-score
 
      Advanced      0.88      0.91      0.90
      Beginner      0.96      0.70      0.81
  Intermediate      0.92      0.95      0.94
 
      accuracy                          0.91
     macro avg      0.92      0.86      0.88
  weighted avg      0.92      0.91      0.91
 
Grapple
               precision    recall  f1-score
 
      Advanced      0.89      0.81      0.85
      Beginner      0.88      0.79      0.83
  Intermediate      0.89      0.94      0.92
 
      accuracy                          0.89
     macro avg      0.89      0.85      0.87
  weighted avg      0.89      0.89      0.89
```

**Precision** is the proportion of positive predictions that were true positives. **Recall** is the proportion of positives the model was able to identify correctly. **F1 scores** combines both precision and recall into a single value and is used when there are imbalance classes within the dataset. In this way we are giving similar importance to false positives and false negatives. Hence, the most important evaluation metric in this model was the 'f1_macro' score, where f1 scores for each class is calculated independently by taking their unweighted mean - giving all classes equal weight. Finally, **accuracy** is the proportion of data points that were correctly organised. 

## Coach report

The `coach_report` function takes a technique and five measurements. It shows the model's estimated probability for each level and compares the athlete with the median values at each level.
 
The athlete in the notebook ("josh") uses made-up values for illustration.

## Limitations

- The method of data collection and how performance levels were assigned, was not verified. The results should be assumed to apply to real athletes
- There are no duplicate rows, but there is no athlete ID. If an athlete contributed several different rows, these could appear in both the training and test sets.
- Beginners make up the smallest group.
- The report is a discussion aid for coaches, not a grading tool.
