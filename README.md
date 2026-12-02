# Аналіз продуктивності SQL-запитів до бази даних

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/andriiyurkivskyi-pi2502-ai/cloud-lab-prizvyshche/blob/main/notebooks/lab_analysis.ipynb)

## Опис проєкту
Навчальний проєкт з аналізу часу виконання SQL-запитів (`SELECT`, `JOIN`, `UPDATE`, `INSERT`, `DELETE`) залежно від використання індексів у базі даних. Виконано за допомогою Python (`pandas`, `matplotlib`) у хмарному середовищі Google Colab.

## Структура репозиторію
- `notebooks/lab_analysis.ipynb` — основний Jupyter Notebook з кодом аналізу та візуалізацією
- `data/sql_queries.csv` — синтетичний набір даних (30 записів)
- `docs/chart.png` — збережена діаграма результатів аналізу

## Як запустити
1. Натисніть кнопку **Open in Colab** на початку цього файлу.
2. У меню Google Colab оберіть **Runtime → Run all** (`Ctrl + F9`).

## Дані
Набір даних є навчальним і згенерований синтетично. Містить 30 рядків та 5 стовпців:
- `query_type` — тип SQL-операції
- `exec_ms` — час виконання запиту в мілісекундах
- `rows` — кількість оброблених рядків
- `index_used` — чи використовувався індекс (`Yes` / `No`)
- `date` — дата виконання запиту

## Результати
Аналіз показав, що запити з використанням індексів виконуються в середньому майже у 8 разів швидше (27 мс проти 218 мс без індексів).

![Діаграма впливу індексів](docs/chart.png)

## Автор
**Юрківський Андрій**, група **Пі-25-02** (Варіант 22)
