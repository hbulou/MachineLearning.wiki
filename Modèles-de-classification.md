# Régression Logistique 
 Malgré son nom, c'est un modèle de classification (généralement binaire). Il estime la probabilité qu'une observation appartienne à une classe donnée en utilisant la fonction sigmoïde :
 
 $$\sigma(z) = \frac{1}{1 + e^{-z}}$$
 
 * **Forces** : Très rapide à entraîner, facile à interpréter (on comprend l'impact de chaque variable via ses coefficients) et peu sujet au surapprentissage si les données sont simples.
 * **Faiblesses** : Elle suppose une relation linéaire entre les variables et la "log-probability". Elle peine face à des relations complexes ou des interactions entre variables sans ingénierie de données préalable.
 * **Cas d'usage** : 
   * Score de crédit, 
   * détection de spam, 
   * quand l'explication du "pourquoi" est aussi importante que la prédiction.