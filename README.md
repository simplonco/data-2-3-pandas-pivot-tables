---
title: "2.3 Pandas - Pivot tables"
description: "Crée des tableaux croisés dynamiques avec Pandas et sa méthode pivot_table(), comme dans Excel, pour résumer des données météo."
show_toc: true
---

Tu te souviens des tableaux croisés dynamiques d'Excel ? Tu peux faire la même chose avec Pandas !

![](images/tableau-croise-dynamique-excel.png)

## Objectifs

* Apprendre à utiliser les tableaux croisés dynamiques dans Pandas.

![](images/pivot-table-pandas.jpg)

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "2.2 Pandas - Apply & Lambda Functions"](https://simplonco.github.io/data-2-2-pandas-apply-lambda-functions/)

## Pivot tables

Chaque objet Pandas hérite (tu te souviens de la POO ?) d'une méthode appelée `.pivot_table()`.

```python
df_weather.pivot_table(columns='OPINION',             # colonnes
                       index='MONTH',                 # lignes
                       values='MAX_TEMPERATURE_C',    # valeurs
                       aggfunc='mean')                # fonction d'agrégation
```

**Documentation officielle sur les tableaux croisés dynamiques**

[https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.pivot_table.html](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.pivot_table.html)
{:.alert-info}

## Challenge

Dans ce challenge, tu vas accomplir une nouvelle série de missions pour apprendre à utiliser Pandas.

Crée une copie du notebook ci-après et réalise les missions qui s'y trouvent : [2.3 Pandas - Pivot tables](https://colab.research.google.com/github/simplonco/data-2-3-pandas-pivot-tables/blob/main/challenge.ipynb)

Tu trouveras aussi tous les exercices du notebook ci-dessous. Les consignes sont en anglais.

Execute the code below before starting the 1st mission. You now have a DataFrame with lots of weather data.

```python
import pandas as pd
import numpy as np
link = "https://raw.githubusercontent.com/simplonco/data-2-3-pandas-pivot-tables/main/data/weather2019.csv"
df_weather = pd.read_csv(link)
```

It's like in Excel, but with Pandas. There are 2 syntaxes, choose your preferred one:

- As a method: `YOUR_DATAFRAME.pivot_table()`
- As a function: `pd.crosstab()`

```python
# Example
df_weather.pivot_table(values='MAX_TEMPERATURE_C', index='MONTH', aggfunc='mean')
```

### Mission 1

Create a pivot table with:

- Months on rows
- the maximum of Max Temperature on values
- Opinion on columns

### Mission 2

Create a pivot table with:

- Days on rows
- Precipitation on values
- Months on columns

### Mission 3

Create a pivot table with:

- Months on rows
- the sum of Precipitations on values

**Then display it as a column chart.** (optional)

### Mission 4

Create a pivot table with:

- Months on rows
- the average of Max Temperature on a first column of values
- the average of Sunhours on a second column of values

### Mission 5 : Chart

Using your favorite library (Matplotlib, Seaborn, Plotly or what you want), draw a chart from the previous pivot table with:

- Temperature in a blue column chart
- Sunhours in a red line plot

Tip: once your pivot table is created, you can help yourself with the `.reset_index()` method.

### Critères de réussite

* Toutes les missions ont été réalisées

---

[Voir la solution](solution){:.alert-info}
