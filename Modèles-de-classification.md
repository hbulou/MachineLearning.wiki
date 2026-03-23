# Régression Logistique 
 Malgré son nom, c'est un modèle de classification (généralement binaire). Il estime la probabilité qu'une observation appartienne à une classe donnée en utilisant la fonction sigmoïde :
 
 $$\sigma(z) = \frac{1}{1 + e^{-z}}$$
 
 * **Forces** : Très rapide à entraîner, facile à interpréter (on comprend l'impact de chaque variable via ses coefficients) et peu sujet au surapprentissage si les données sont simples.
 * **Faiblesses** : Elle suppose une relation linéaire entre les variables et la "log-probability". Elle peine face à des relations complexes ou des interactions entre variables sans ingénierie de données préalable.
 * **Cas d'usage** : 
   * Score de crédit, 
   * détection de spam, 
   * quand l'explication du "pourquoi" est aussi importante que la prédiction.

# Machine à Vecteurs de Support (SVM) : Le "Géomètre"

Le but du SVM est de trouver l'hyperplan (une frontière) qui sépare les classes avec la plus grande marge possible. S'il ne peut pas séparer les données linéairement, il utilise une "astuce de noyau" (Kernel Trick) pour projeter les données dans un espace de dimension supérieure.

* **Forces** : Très efficace dans les espaces à haute dimension (beaucoup de variables). Il est robuste face aux valeurs aberrantes tant qu'elles ne sont pas des "vecteurs de support".

* **Faiblesses** : Devient très lent et gourmand en mémoire sur de gros jeux de données. Le choix du noyau (linéaire, polynomial, RBF) peut être complexe.

* **Cas d'usage** : 
  * Reconnaissance d'images, 
  * classification de textes, 
  * bio-informatique.

# XGBoost : Le "Champion de la Compétition"
XGBoost (Extreme Gradient Boosting) est une implémentation optimisée des arbres de décision boostés. Au lieu de construire un seul arbre complexe, il construit une forêt de petits arbres de manière séquentielle, où chaque nouvel arbre tente de corriger les erreurs des précédents.

* **Forces** : Performance exceptionnelle sur les données structurées (tableaux, Excel). Il gère nativement les données manquantes, permet une régularisation pour éviter le surapprentissage et est extrêmement rapide grâce au calcul parallèle.

* **Faiblesses** : C'est une "boîte noire" (difficile de comprendre exactement comment il arrive à une décision précise). Il nécessite un réglage fin des hyperparamètres pour donner son plein potentiel.

* **Cas d'usage** : 
  * Compétitions Kaggle, 
  * systèmes de recommandation, 
  * prédiction de désabonnement (churn).


# Tableau Comparatif Rapide
|Caractéristique | Régression Logistique | SVM | XGBoost|
|-- | -- | -- | --|
|Complexité | Faible | Modérée | Élevée|
|Interprétabilité | Excellente | Difficile | Modérée (Feature Importance)|
|Vitesse | Très rapide | Dépend de la taille | Rapide (Parallélisé)|
|Type de données | Linéaires | Diverses (via Kernels) | Non-linéaires / Complexes|

