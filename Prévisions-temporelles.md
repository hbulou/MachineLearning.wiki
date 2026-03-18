# Prévision de séries temporelles

## Les modèles statistiques classiques
* ARIMA
* SARIMA
* ETS
* VAR

mais
* Problèmes liés à ARIMA/SARIMA
  * Nécessite une différenciation manuelle et une décomposition saisonnière.
  * Difficultés liées aux dépendances à long terme
  * Ne peut pas traiter de grandes quantités de données multivariées
  * Mauvaises performances lors de changements de régime et d'anomalies

* Problèmes liés à VAR/ETS
  * La VAR devient coûteuse en calcul avec de nombreuses fonctionnalités
  * Le système d'échange de quotas d'émission (ETS) suppose des tendances exponentielles régulières, mais il échoue en cas de régimes abrupts.
  * Capacité limitée à apprendre les interactions entre séries
  
À mesure que le volume et la variété des données augmentent, les modèles classiques deviennent des goulots d'étranglement.

## Les modèles d'apprentissage profond

### Les LSTM/GRU

Les modèles d'apprentissage profond (initialement LSTM/GRU) ont amélioré les prévisions en apprenant des schémas non linéaires. Cependant, les LSTM souffraient encore de :
* Dégradés qui disparaissent
* Mémoire limitée pour les longues séquences
* Difficulté d'extrapolation aux données multivariées

### Les Transformers

#### Comparaison Transformers/méthodes de prévisions classiques

* Méthodes de prévision classiques :
  * ARIMA, SARIMA, Lissage exponentiel, Prophet
  * S'appuyer sur des hypothèses statistiques (stationnarité, linéarité)
  * Ingénierie manuelle des fonctionnalités
  * Capacité limitée à saisir des modèles complexes

* Transformateurs d'apprentissage profond pour la prévision :
  * Mécanismes d'auto-attention pour saisir les dépendances à long terme
  * Apprenez des tendances directement à partir des données sans hypothèses fortes.
  * Gérer naturellement les séries temporelles multivariées
  * Modèles : Transformateur de fusion temporelle (TFT), Informer, Autoformer, PatchTST, TimeGPT
  

#### Avantages des Transformers
1. Dépendances à long terme — Le mécanisme d'attention capture les relations à travers des moments éloignés.
2. Relations multivariées — Modélise naturellement les interactions entre plusieurs séries temporelles
3. Variables exogènes — Intègrent de manière transparente les facteurs externes (météo, jours fériés, promotions)
4. Modèles non linéaires — Capture les dynamiques temporelles complexes et non linéaires
5. Évolutivité — Gère mieux les données multidimensionnelles que les méthodes classiques
6. Apprentissage par transfert — Les modèles pré-entraînés peuvent s'adapter à de nouveaux domaines avec des données limitées.
7. Les transformateurs sont modulaires :
   * Encodeur uniquement (par exemple, Informer , iTransformer )
   * Décodeur uniquement (par exemple, TimeGPT , Chronos )
   * Encodeur-décodeur (par exemple, transformateur de fusion temporelle )
8. Les Transformers peuvent ingérer :
   * Valeurs manquantes (les modèles appris les complètent)
   * Échantillonnage inégal
   * Granularité mixte (horaire + journalière + hebdomadaire)
9. Des modèles de base pré-entraînés existent : Tout comme le traitement automatique du langage naturel (TALN) est passé à la prototypage rapide (GPT), le traitement des séries temporelles est en train d'évoluer en raison de :
   * TimeGPT
   * Chronos (Amazon)
   * Moirai (Salesforce)
   * Lag-Llama
   * TimesFM (Google)
   * Ces modèles sont entraînés sur des billions d'étapes temporelles issues de données mondiales
   



#### Quand utiliser les transformateurs ?
* Grands ensembles de données (des milliers de points temporels)
* Plusieurs séries temporelles interreliées
* Saisonnalité et tendances complexes
* De nombreuses covariables externes sont disponibles.
* Nécessité de prévisions probabilistes



Suite -->  cf https://pub.towardsai.net/replacing-classical-forecasting-with-deep-learning-transformers-bfc5f874055b