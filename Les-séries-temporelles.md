
# Détection d'anomalie dans les séries temporelle
source : 
- [Anomaly Detection on Time-Series Data, Bhargavi Guddati, 2026](https://medium.com/@bhargavi_guddati/anomaly-detection-on-time-series-data-0530a6e9cb56)
- [Master Anomaly Detection in Time Series Data: Techniques, Algorithms, and Real-World Applications,Gaurav Garkoti, 2025](https://ggarkoti02.medium.com/master-anomaly-detection-in-time-series-data-techniques-algorithms-and-real-world-applications-d789066a1cac)
## Qu'est-ce qu'une anomalie dans les données de séries temporelles ?
Une anomalie est un point de données (ou une séquence) qui s'écarte significativement du comportement normal.

Exemples :
- Un pic soudain de trafic sur le site web à 3 h du matin
- Une baisse des relevés du capteur due à une panne de l'appareil
- Une augmentation inhabituelle du nombre de clients dans un magasin fermé

## Pourquoi la détection d'anomalies dans les séries temporelles est difficile
Les données de séries temporelles contiennent naturellement :
- Tendances (augmentation ou diminution progressive)
- Saisonnalité (variations quotidiennes ou hebdomadaires)
- Bruit (fluctuations aléatoires)

Point clé : une valeur n’est pas anormale simplement parce qu’elle est élevée. Elle est anormale à un instant précis.
 - 1000 visiteurs à midi = normal ;
 - 1000 visiteurs à 3 h du matin = anomalie

## Apprenez à quoi ressemble la « normalité ».
Avant de détecter les anomalies, le système doit apprendre le comportement normal :
 - Plage de valeurs attendues
 - Tendance à long terme
 - Répétition des schémas saisonniers

### Méthode 1 : Seuil statistique (score Z)
L'analyse du score Z, longtemps considérée comme la référence, identifie les points s'écartant significativement de la moyenne. 
C'est l'approche la plus simple ; elle suppose que les données suivent une distribution normale.
L'approche est simple : calculer la moyenne et l'écart type à partir des données historiques, puis signaler comme anomalies les observations dépassant trois écarts types. Cependant, les méthodes statistiques peinent à traiter les données non stationnaires, les variations saisonnières et les ruptures multiples. Elles sont plus performantes sur des données relativement stables et suivant une distribution normale, ce qui représente une limitation dans les situations réelles.

```python
import numpy as np 

def  z_score_anomaly ( data, threshold= 3 ): 
    mean = np.mean(data) 
    std = np.std(data) 
    z_scores = (data - mean) / std 
    anomalies = np. abs (z_scores) > threshold 
    return anomalies
```
Quand l'utiliser : Pour des données simples et stationnaires, sans tendance.
### Méthode 2 : Moyenne mobile + Résidus
Fonctionne bien avec des données présentant des tendances régulières.
```python
import pandas as pd 

def  moving_average_anomaly ( series, window= 10 , threshold= 2 ): 
    rolling_mean = series.rolling(window).mean() 
    residual = series - rolling_mean 
    std = residual.std() 

    return  abs (residual) > threshold * std
```
Pourquoi ça marche : Chaque point est comparé à son contexte local, et non à la moyenne globale.
### Méthode 3 : Décomposition saisonnière
Idéal pour les données présentant des schémas périodiques marqués.
```python
from statsmodels.tsa.seasonal import seasonal_decompose 

def seasonal_anomaly(series, period = 24 ): 
    result  = seasonal_decompose(series, model = 'additive' , period = period ) 
    residual = result.resid 
    threshold =  3  * residual.std() 
    return  abs (residual) > threshold
```
Fonctionnement : Permet de séparer la tendance, la saisonnalité et les résidus (où se cachent les anomalies).

### Méthode 4 : Apprentissage automatique (forêt d’isolation)
Permet d'isoler les schémas rares sans faire d'hypothèses.
Isolation Forest représente un changement de paradigme dans la détection d'anomalies. Au lieu de modéliser le comportement normal, Isolation Forest isole explicitement les anomalies à l'aide de forêts aléatoires. L'idée est simple : les anomalies sont peu nombreuses et différentes, ce qui les rend plus faciles à isoler que les points normaux. Cet algorithme excelle avec les données de grande dimension et s'adapte automatiquement aux variations de densité. Pour les séries temporelles, Isolation Forest peut être appliqué à des caractéristiques dérivées telles que les statistiques glissantes, les caractéristiques décalées ou les composantes décomposées, ce qui le rend flexible pour l'analyse des tendances temporelles.

```python
from sklearn.ensemble import IsolationForest 

def  isolation_forest_anomaly ( data, contamination= 0.02 ): 
    model = IsolationForest(contamination=contamination) 
    preds = model.fit_predict(data.reshape(- 1 , 1 )) 
    return preds == - 1
```
Quand l'utiliser : Modèles inconnus, données irrégulières, séries chronologiques multivariées.


### Méthode 5 : Local Outlier Factor (LOF) 
Le facteur d'anomalie locale (LOF) étend ce concept d'isolation forest en identifiant les anomalies basées sur la densité. Contrairement aux méthodes statistiques qui supposent un seuil global, le LOF s'adapte localement : ce qui est normal dans une région peut être anormal dans une autre. Cette approche adaptative permet de saisir les anomalies contextuelles, tant globales que locales, essentielles pour les modèles temporels complexes présentant des propriétés statistiques variables selon les périodes.

### Méthode 5 : Apprentissage profond (auto-encodeurs)
Apprend à reconstruire des séquences normales. Une erreur de reconstruction élevée = anomalie.
Les auto-encodeurs et les modèles d'apprentissage profond ont révolutionné la détection d'anomalies. Un auto-encodeur apprend à compresser les séquences temporelles en représentations de faible dimension, puis les reconstruit. Les motifs normaux sont reconstruits avec précision ; les motifs anormaux présentent une erreur de reconstruction élevée. Cette approche capture automatiquement les dépendances temporelles complexes sans intervention manuelle sur les caractéristiques. Sa force réside dans la gestion des relations non linéaires et la prédiction à plusieurs pas, mais son principal défi est l'entraînement sur de vastes ensembles de données étiquetées.

```python
import numpy as np 

def  reconstruction_error ( original, reconstruit ): 
    return np.mean((original - reconstruit) ** 2 )
```
Quand l'utiliser : Modèles complexes, données multivariées, dépendances à long terme.

### Méthode 7 : ARIMA

Voir également [Modèles de séries temporelles](https://github.com/hbulou/MachineLearning/wiki/Mod%C3%A8les-de-s%C3%A9ries-temporelles)

Les approches basées sur ARIMA exploitent les résidus de prévision pour la détection d'anomalies. Le principe est simple : ajuster un modèle ARIMA aux données historiques, puis prévoir les valeurs futures. Les points où les valeurs réelles s'écartent significativement des prédictions sont signalés comme des anomalies. ARIMA excelle avec des données stationnaires ou différenciées et fonctionne particulièrement bien pour les séries univariées présentant des structures d'autocorrélation claires. Cependant, ARIMA exige une sélection rigoureuse des paramètres et devient inefficace lorsque les tendances changent fondamentalement.

## Types d'anomalies
<img width="1000" height="553" alt="image" src="https://github.com/user-attachments/assets/28fa8963-bd42-415a-b329-fc670f5c40c5" />

Les anomalies des séries temporelles se répartissent en trois catégories distinctes. 
- Les **anomalies ponctuelles** sont des valeurs inhabituelles isolées, comme une hausse soudaine de la température ou un pic inattendu de latence du réseau. 
- Les **anomalies contextuelles** sont des valeurs anormales dans un contexte spécifique : une forte consommation d’énergie pendant les vagues de chaleur estivales par rapport à l’hiver, rendant un même niveau de consommation normal ou anormal selon la saison.
- Les **anomalies collectives** concernent des schémas qui apparaissent anormaux dans leur ensemble, même si les points individuels semblent raisonnables : une dégradation progressive des performances ou un schéma de trading inhabituel s’étendant sur plusieurs jours. 




## Mise en oeuvre
```python
Exemple concret : Analyse du trafic piétonnier
import pandas as pd 
import numpy as np 
from statsmodels.tsa.seasonal import seasonal_decompose 

# Générer les données de fréquentation des magasins (1 semaine, par heure)
 hours = pd.date_range( '2024-01-01' , periods= 24 * 7 , freq= 'H' ) 
hour_of_day = hours.hour 

# Normal : affluence de 9 h à 21 h, faible la nuit
 base = 100 + 80 * ((hour_of_day >= 9 ) & (hour_of_day <= 21 )) 
traffic = pd.Series(base + np.random.normal( 0 , 10 , len (hours)), index=hours) 

# Injecter des anomalies
 traffic.iloc[ 15 ] = 200    # Pic à 3 h (problème de caméra)
 traffic.iloc[ 75 ] = 5      # Baisse en journée (panne) 

# Détecter
 résultat = seasonal_decompose(traffic, model= 'additive' , period= 24 ) 
résidu = résultat.resid 
anomalies = abs (résiduel) > 3 * résidu.std() 

print ( f"Détecté {anomalies. sum ()} anomalies" )
```

## Réduire les faux positifs

1. Régler la sensibilité
```python
modèle = IsolationForest(contamination= 0,02 )   # Signaler seulement 2%
```
2. Exiger la persistance
```python
# Signaler uniquement si l'anomalie dure au moins 3 points consécutifs
 (nombre_consécutifs >= 3)
```
3. Utiliser l'ensemble
```python
# Vote : signaler si 2 méthodes ou plus concordent.
 votes = méthode1 + méthode2 + méthode3 
anomalies = votes >= 2
```

-----------------------------------------------------------------------------------------------------------------
# bibliothèque d'apprentissage automatique spécialement conçue pour les données de séries temporelles

## Prophet (Facebook)

Prophet, la bibliothèque de prévision de séries temporelles de Facebook, combine la décomposition saisonnière et la détection de ruptures. En modélisant explicitement la tendance, la saisonnalité et les effets des jours fériés, Prophet identifie automatiquement les anomalies comme des écarts par rapport à ces composantes. Son principal avantage réside dans l'interprétabilité : on comprend précisément pourquoi un point est signalé. Cela la rend idéale pour les contextes professionnels où l'explicabilité est essentielle, même si elle est moins flexible que l'apprentissage profond pour les modèles extrêmement complexes.

## tslearn
Elle intègre des outils 
- de prétraitement, 
- de clustering, 
- de classification 
- de régression compatibles 
avec les séquences univariées et multivariées. 
Ses atouts majeurs résident dans ses mesures de distance avancées, telles que l'alignement temporel dynamique (DTW), et ses algorithmes adaptés à la structure des séries temporelles.

Mise en oeuvre : [tslearn for Time Series Analysis with Python, Kyle Jones, 2025](https://medium.com/@kyle-t-jones/tslearn-for-time-series-analysis-with-python-237b5139c67e)
