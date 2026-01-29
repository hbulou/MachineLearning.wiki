
[Détection d'anomalie dans les séries temporelle](#detection-d-anomalie-dans-les-series-temporelle)

[Bibliothèque d'apprentissage automatique spécialement conçue pour les données de séries temporelles](#bibliotheque-d-apprentissage-automatique-specialement-concue-pour-les-donnees-de-series-temporelles)

[Mise en oeuvre](#mise-en-oeuvre)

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

### Méthode 4 : Apprentissage automatique ([Isolation Forest](https://github.com/hbulou/MachineLearning/wiki/Isolation-Forest))
Permet d'isoler les schémas rares sans faire d'hypothèses.
[Isolation Forest](https://github.com/hbulou/MachineLearning/wiki/Isolation-Forest) représente un changement de paradigme dans la détection d'anomalies. Au lieu de modéliser le comportement normal, [Isolation Forest](https://github.com/hbulou/MachineLearning/wiki/Isolation-Forest) isole explicitement les anomalies à l'aide de forêts aléatoires. L'idée est simple : les anomalies sont peu nombreuses et différentes, ce qui les rend plus faciles à isoler que les points normaux. Cet algorithme excelle avec les données de grande dimension et s'adapte automatiquement aux variations de densité. Pour les séries temporelles, [Isolation Forest](https://github.com/hbulou/MachineLearning/wiki/Isolation-Forest) peut être appliqué à des caractéristiques dérivées telles que les statistiques glissantes, les caractéristiques décalées ou les composantes décomposées, ce qui le rend flexible pour l'analyse des tendances temporelles.

```python
from sklearn.ensemble import IsolationForest 

def  isolation_forest_anomaly ( data, contamination= 0.02 ): 
    model = IsolationForest(contamination=contamination) 
    preds = model.fit_predict(data.reshape(- 1 , 1 )) 
    return preds == - 1
```
Quand l'utiliser : Modèles inconnus, données irrégulières, séries chronologiques multivariées.


### Méthode 5 : Local Outlier Factor (LOF) 
Le facteur d'anomalie locale (LOF) étend ce concept d'[Isolation Forest](https://github.com/hbulou/MachineLearning/wiki/Isolation-Forest) en identifiant les anomalies basées sur la densité. Contrairement aux méthodes statistiques qui supposent un seuil global, le LOF s'adapte localement : ce qui est normal dans une région peut être anormal dans une autre. Cette approche adaptative permet de saisir les anomalies contextuelles, tant globales que locales, essentielles pour les modèles temporels complexes présentant des propriétés statistiques variables selon les périodes.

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

-----------------------------------------------------------------------------------------------------------------
# Mise en oeuvre

La détection d'anomalies dans les séries temporelles fait le lien entre statistiques, apprentissage automatique et expertise métier. Aucun algorithme n'est universel. Pour réussir, il est essentiel de comprendre la structure temporelle des données, de concevoir soigneusement les caractéristiques et de les valider rigoureusement à l'aide de métriques spécifiques au domaine. Commencez par des bases statistiques simples, complexifiez progressivement les résultats avec des modèles d'apprentissage automatique et veillez toujours à ce que les données restent interprétables pour les parties prenantes.

La détection efficace des anomalies ne se limite pas à l'application d'un algorithme. Il faut commencer par le prétraitement des données : gérer les valeurs manquantes, normaliser les échelles si l'on utilise des algorithmes sensibles à l'amplitude, et vérifier que les données d'entraînement sont bien représentatives du comportement normal. L'utilisation de données d'entraînement polluées (c'est-à-dire contenant des anomalies) biaise l'ensemble du système.

Ensuite, mettez en œuvre une ingénierie des caractéristiques adaptée à votre domaine. Pour les données financières, les variations en pourcentage sont plus pertinentes que les variations absolues. Pour les données de capteurs IoT, les statistiques glissantes (moyenne mobile, écart-type glissant) permettent de saisir le contexte. Concernant le trafic réseau, les caractéristiques basées sur des ratios (taille de la requête par rapport à la valeur de référence) sont souvent plus performantes que les valeurs brutes.

Le choix d'un algorithme nécessite de bien comprendre les compromis qu'il implique. Besoin d'interprétabilité ? Privilégiez les méthodes statistiques ou les approches basées sur ARIMA. Vous travaillez avec des données multivariées de grande dimension ? [Isolation Forest](https://github.com/hbulou/MachineLearning/wiki/Isolation-Forest) est une solution idéale. Vous devez gérer des dépendances temporelles non linéaires complexes ? Pensez aux auto-encodeurs. La plupart des systèmes en production utilisent des approches d'ensemble, combinant plusieurs algorithmes et identifiant les points de convergence entre les différentes méthodes.

L'évaluation et la validation présentent leurs propres défis. Les métriques traditionnelles comme la précision et le rappel nécessitent des données étiquetées, ce qui est coûteux pour les séries temporelles. Il est donc préférable d'utiliser des méthodes de validation alternatives : l'examen par un expert du domaine des anomalies signalées, le backtesting avec des données d'incidents connus ou l'injection synthétique d'anomalies dans des données saines. Il est essentiel de toujours valider le comportement de votre algorithme lors d'événements anormaux connus dans votre domaine.

-----------------------------------------------------------------------------------------------------------------
# Considérations pratiques relatives au déploiement

La scalabilité est essentielle. Le traitement de données en flux continu exige des algorithmes efficaces qui mettent à jour les modèles de manière incrémentale sans retraiter l'intégralité de l'historique. [Isolation Forest](https://github.com/hbulou/MachineLearning/wiki/Isolation-Forest) gère cela mieux que les méthodes nécessitant un réentraînement complet. La détection d'anomalies en temps réel requiert une latence inférieure à la seconde ; il faut éviter les approches impliquant des opérations matricielles complexes ou un entraînement itératif.

Le réglage des seuils est crucial. Des seuils trop bas génèrent de faux positifs et surchargent les opérateurs. Des seuils trop élevés masquent les anomalies réelles. Utilisez des indicateurs de performance clés pour définir ces seuils : le coût des fausses alertes par rapport au coût des anomalies non détectées. En matière de détection de la fraude, manquer ne serait-ce que quelques cas coûte plus cher que d'enquêter sur des faux positifs.

# Orientations futures et techniques émergentes (post janvier 2026)

La détection d'anomalies est en constante évolution. Les auto-encodeurs variationnels (VAE) offrent une interprétation probabiliste des anomalies. Les modèles basés sur les transformeurs capturent mieux les dépendances temporelles à long terme que les RNN. Les réseaux de neurones graphiques détectent les anomalies dans les systèmes multivariés où les variables interagissent. L'apprentissage auto-supervisé réduit la dépendance aux données étiquetées.

Les systèmes les plus performants associent les méthodes statistiques classiques à l'apprentissage automatique moderne : les analyses statistiques de référence permettent de détecter rapidement les écarts manifestes, tandis que les modèles d'apprentissage automatique identifient les anomalies contextuelles subtiles qui échapperaient à l'œil humain. Cette approche hybride offre un équilibre optimal entre interprétabilité, efficacité de calcul et précision de détection.

