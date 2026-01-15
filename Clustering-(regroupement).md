# Clustering conventionnel

# clustering spectral

Le clustering est souvent introduit par le biais d'algorithmes tels que K-Means ou le clustering hiérarchique. Bien que performantes, ces méthodes rencontrent des difficultés lorsque les données sont non convexes , en forme de variété ou connectées de manière complexe.

C'est là que le clustering spectral excelle.

Le clustering spectral aborde le clustering non pas comme un problème géométrique, mais comme un problème de partitionnement de graphes , ce qui en fait l'une des techniques de clustering les plus élégantes et les plus puissantes disponibles.


## L'intuition fondamentale
Au lieu de regrouper directement les points dans l'espace des caractéristiques, le clustering spectral :
1. Traite les points de données comme des nœuds dans un graphe
2. Relie les points similaires à l'aide d'arêtes
3. Utilise la théorie des graphes et l'algèbre linéaire pour découvrir des groupements naturels.

L'idée principale est simple :
<pre>
Les points fortement connectés doivent appartenir au même groupe.
</pre>

## Une motivation visuelle
Imaginez des données en forme de deux lunes imbriquées. L'algorithme K-Means échoue car il suppose des clusters sphériques. Mais si vous reliez les points voisins par des arêtes, les deux lunes deviennent deux composantes faiblement connexes dans un graphe.

Le clustering spectral identifie ces composantes en analysant le spectre (valeurs propres) du graphe.

...

## Mise en œuvre pratique (Python)
```python
from sklearn.cluster import SpectralClustering 
from sklearn.datasets import make_moons 

X, _ = make_moons(n_samples= 300 , noise= 0.05 ) 
sc = SpectralClustering( 
    n_clusters= 2 , 
    affinity= 'rbf' , 
    gamma= 15 , 
    random_state= 42
 ) 
labels = sc.fit_predict(X) 


# Tracé
 plt.figure(figsize=( 6 , 5 )) 
plt.scatter(X[:, 0 ], X[:, 1 ], s= 30 ) 
plt.xlabel( "Caractéristique 1" ) 
plt.ylabel( "Caractéristique 2" ) 
plt.title( "Jeu de données Two Moons" ) 
plt.show()
```
<img width="720" height="582" alt="image" src="https://github.com/user-attachments/assets/612fea98-4656-4acf-a3ef-e86a75f93398" />

<img width="720" height="585" alt="image" src="https://github.com/user-attachments/assets/3529ca29-0d2d-4b53-8754-e0346a0a3e2a" />

# bibliographie
[Spectral Clustering, [Roshmita Dey], 2026](https://medium.com/@roshmitadey/spectral-clustering-24184a01939e)