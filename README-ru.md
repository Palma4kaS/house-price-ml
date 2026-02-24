# Предсказание цен на дома

## О проекте
ML проект для предсказания цен на дома на основе датасета с Kaggle.

## Датасет
[Housing Prices Competition for Kaggle Learn Users](https://www.kaggle.com/competitions/home-data-for-ml-course)

## Модели
| Модель | Признаки | R² |
|--------|----------|----|
| Линейная регрессия | 5 | 0.794 |
| Random Forest | 5 | 0.878 |
| Random Forest | 36 (все числовые) | 0.898 |

## Как запустить
1. Скачай `train.csv` и `test.csv` по ссылке из датасета выше
2. Помести файлы в директорию `First test/`
3. Открой и запусти `First test/house_price.ipynb`

## Стек
- Python, pandas, scikit-learn, matplotlib