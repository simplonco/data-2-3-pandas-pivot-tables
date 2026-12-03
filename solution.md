---
title: "2.3 Pandas - Pivot tables - Solution"
description: "Crée des tableaux croisés dynamiques avec Pandas et sa méthode pivot_table(), comme dans Excel, pour résumer des données météo."
show_toc: true
parent: "2.3 Pandas - Pivot tables"
---

Voici une solution pour chaque mission du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-2-3-pandas-pivot-tables/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton tableau croisé contient les mêmes valeurs, il est tout aussi valable !

```python
import pandas as pd
import numpy as np
link = "https://raw.githubusercontent.com/simplonco/data-2-3-pandas-pivot-tables/main/data/weather2019.csv"
df_weather = pd.read_csv(link)
```

## Exemple : les deux syntaxes

```python
# Avec la méthode .pivot_table() du DataFrame
print(df_weather.pivot_table(values='MAX_TEMPERATURE_C', index='MONTH', aggfunc='mean'))

# Avec la fonction pd.crosstab() : on lui passe des Séries, pas des noms de colonnes
print(pd.crosstab(index=df_weather['MONTH'], columns='mean',
                  values=df_weather['MAX_TEMPERATURE_C'], aggfunc='mean'))
```

Les deux tableaux contiennent les mêmes valeurs (8.16 °C de moyenne en janvier, 26.81 °C en juillet…). La suite utilise `.pivot_table()`.

## Mission 1

> Create a pivot table with: Months on rows, the maximum of Max Temperature on values, Opinion on columns.

```python
print(df_weather.pivot_table(values='MAX_TEMPERATURE_C', index='MONTH', columns='OPINION', aggfunc='max'))
# OPINION   bad  good  not good not bad  very bad  very good
# MONTH
# 1        11.0   NaN               NaN      10.0        NaN
# 2        13.0  20.0              17.0      12.0        NaN
# ...
# 12       13.0   NaN              13.0      14.0        NaN
```

Un `NaN` signifie qu'aucun jour du mois n'a reçu cette opinion : par exemple, aucun jour de janvier n'a été jugé « good ».

## Mission 2

> Create a pivot table with: Days on rows, Precipitation on values, Months on columns.

```python
print(df_weather.pivot_table(values='PRECIP_TOTAL_DAY_MM', index='DAY', columns='MONTH'))
# MONTH    1     2     3     4     5     6     7    8     9     10    11    12
# DAY
# 1       0.2   7.3   0.0   2.0   6.0   0.0   1.0  0.0   0.0   5.7  14.5   0.0
# 2       0.0   1.0   4.9   1.8   0.4   0.0   0.0  0.0   0.0   0.2  11.0   0.0
# ...
```

Sans `aggfunc`, Pandas calcule la moyenne (`'mean'`). Ici, chaque case ne correspond qu'à un seul jour : la moyenne vaut donc la valeur du jour. Les jours qui n'existent pas (30 février, 31 avril…) apparaissent en `NaN`.

## Mission 3

> Create a pivot table with: Months on rows, the sum of Precipitations on values. Then display it as a column chart. (optional)

```python
df_precipitation = df_weather.pivot_table(values='PRECIP_TOTAL_DAY_MM', index='MONTH', aggfunc='sum')
print(df_precipitation)
#        PRECIP_TOTAL_DAY_MM
# MONTH
# 1                     58.2
# 2                     82.5
# ...
# 11                   198.6
# 12                   177.6

df_precipitation.plot(kind='bar', figsize=(15, 5), rot=0, title='Précipitations (mm)')
```

Un DataFrame possède sa propre méthode `.plot()` : `kind='bar'` trace un diagramme en colonnes, avec l'index (les mois) en abscisse. Novembre est de loin le mois le plus pluvieux de 2019.

## Mission 4

> Create a pivot table with: Months on rows, the average of Max Temperature on a first column of values, the average of Sunhours on a second column of values.

```python
df_temp_sun = df_weather.pivot_table(values=['MAX_TEMPERATURE_C', 'SUNHOUR'], index='MONTH', aggfunc='mean')
print(df_temp_sun)
#        MAX_TEMPERATURE_C    SUNHOUR
# MONTH
# 1               8.161290   5.709677
# 2              12.750000   8.346429
# ...
# 12             10.677419   5.912903
```

Pour obtenir plusieurs colonnes de valeurs, on passe une **liste** de colonnes à `values`. Si tu veux une fonction d'agrégation différente par colonne, `aggfunc` accepte aussi un dictionnaire : `aggfunc={'MAX_TEMPERATURE_C': 'mean', 'SUNHOUR': 'sum'}`.

## Mission 5 : Chart

> Draw a chart from the previous pivot table with: Temperature in a blue column chart, Sunhours in a red line plot.

```python
import matplotlib.pyplot as plt

# reset_index() transforme l'index MONTH en colonne classique
df_chart = df_temp_sun.reset_index()
print(df_chart.head(3))
#    MONTH  MAX_TEMPERATURE_C   SUNHOUR
# 0      1           8.161290  5.709677
# 1      2          12.750000  8.346429
# 2      3          13.064516  9.077419

plt.bar(df_chart['MONTH'], df_chart['MAX_TEMPERATURE_C'], color='blue', label='Température max moyenne (°C)')
plt.plot(df_chart['MONTH'], df_chart['SUNHOUR'], color='red', label="Heures d'ensoleillement moyennes")
plt.title("Températures et durée d'ensoleillement en 2019")
plt.xlabel('Mois')
plt.xticks(df_chart['MONTH'])
plt.legend(loc='upper left')
plt.show()
```

Grâce à `reset_index()`, le mois devient une colonne `MONTH` qu'on peut passer en abscisse à `plt.bar()` et `plt.plot()`. Les deux tracés partagent le même axe : on voit que la température et l'ensoleillement suivent la même courbe au fil de l'année.
