# Ранжирование объявлений на Авито

Задача — поднять в топ-10 объявления, которые покупатель откроет или по которым свяжется с продавцом. Я обучил CatBoost, LightGBM и XGBoost и объединил их прогнозы. На Stepik получил NDCG@10 = 0,3195.

## Как запустить

1. Положите рядом с ноутбуком файлы из задания `train.csv.gz`, `test.csv.gz` и `sample_submission.csv`.
2. Установите библиотеки командой `pip install jupyterlab numpy pandas matplotlib scikit-learn catboost lightgbm xgboost`.
3. Откройте [ноутбук](avito_classic_ml.ipynb) в Jupyter и запустите все ячейки по порядку.

В той же папке появятся `submission_classic.csv` с прогнозами и `submission-classic-top10.txt` для Stepik.
