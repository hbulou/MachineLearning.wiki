
# Ressources à lire

* [Segmentation avec U-Net : "U-net Medical Segmentation with TensorFlow and Keras (Polyp segmentation)"](https://eranfeit.net/u-net-medical-segmentation-with-tensorflow-and-keras-polyp-segmentation/)
* [UNet PyTorch Tutorial: Build a Segmentation Model, 2026](https://medium.com/image-segmentation-tutorials/unet-pytorch-tutorial-build-a-segmentation-model-eb62e8525b75)

# Introduction
Il existe trois types de segmentation.

## Segmentation sémantique 
chaque pixel est étiqueté avec une classe.
Par exemple : « tous ces pixels représentent la route », « tous ces pixels représentent le ciel », « tous ces pixels représentent l’herbe ».
Mais cette méthode ne précise pas quelle voiture est laquelle ni combien de personnes sont présentes dans l’image.
Chaque pixel représentant une « personne » est simplement représenté par « personne ».

## Segmentation d'instances 
 chaque objet est identifié séparément.
On ne parle pas simplement de « personne »
, mais de « Personne 1 », « Personne 2 », « Personne 3 », et on dessine un masque distinct pour chacune.
Cependant, la segmentation d'instances se concentre généralement sur les « choses » — les objets que l'on peut compter — et ne prend pas toujours en compte l'arrière-plan, comme le ciel ou la route, avec une précision pixel par pixel.

## Segmentation panoptique

[Source : Segmentation panoptique Detectron2 simplifiée pour les débutants](https://medium.com/image-segmentation-tutorials/detectron2-panoptic-segmentation-made-easy-for-beginners-9f56319bb6cc)

Elle offre les deux simultanément.
Elle vous permet de comprendre la scène dans son ensemble grâce à :
1. Attribuer une étiquette sémantique à chaque pixel (route, ciel, mur, herbe, etc.).
2. Séparer chaque instance d'objet distincte (Personne 1 vs Personne 2, Voiture 1 vs Voiture 2, etc.).

Ainsi, au lieu de simplement dire « il y a des voitures ici », la segmentation panoptique peut vous indiquer :

* quels pixels appartiennent exactement à la voiture 1,
* qui appartiennent à la voiture 2,
* quels pixels représentent la route,
* quels pixels représentent le trottoir,
* quels pixels sont en train de se construire,
* et quels pixels représentent le ciel.

Autrement dit, la segmentation panoptique répond à deux questions à la fois :
* « Que représente tout cela sur cette image ? »
* « Où se trouve exactement chaque élément sur l’image ? »

C'est pourquoi cette technologie est si précieuse en robotique, conduite autonome, analyse des données de vente au détail, zones de sécurité, analyse des données sportives, imagerie médicale, et bien plus encore.
Elle ne se contente pas de détecter des objets ;
elle permet de comprendre l'environnement dans son intégralité.

# Les différentes techniques de segmentation

## Segmentation d'images par la méthode de seuillage d'Otsu

[source](https://medium.com/imagecraft/image-segmentation-using-otsus-thresholding-method-f45b1d4bdf22)

Le seuillage est une technique de segmentation de base qui permet de diviser une image en niveaux de gris en deux régions : le premier plan et l’arrière-plan. Ce processus convertit l’image en une représentation binaire en comparant l’intensité de chaque pixel à une valeur seuil prédéfinie ; les pixels dont l’intensité est supérieure au seuil sont classés comme objet, tandis que les autres sont considérés comme arrière-plan.

Cette approche nécessite la définition d'un seuil permettant de séparer correctement les deux régions. L'analyse de l'histogramme d'intensité est particulièrement utile dans ce contexte, car, dans de nombreux cas, le fond et l'objet présentent des distributions d'intensité distinctes.

<img width="643" height="343" alt="image" src="https://github.com/user-attachments/assets/ea6222b9-6107-4962-87c9-0bd451e53fc0" />

Les méthodes de seuillage automatique exploitent cette caractéristique pour déterminer le seuil de manière simple et rapide. L'un des plus utilisés est l'algorithme d'Otsu, qui sélectionne le seuil optimal en maximisant la séparabilité statistique entre les deux classes de pixels.

### Comment ça marche
L'algorithme d'Otsu détermine automatiquement un seuil global en analysant la distribution d'intensité de l'image. Son objectif est de trouver la valeur de seuil qui sépare les pixels en deux classes de la manière la plus discriminante possible, en se basant uniquement sur les informations statistiques fournies par l'histogramme.

1. Calcul de l'histogramme
Le processus commence par le calcul de l'histogramme de l'image en niveaux de gris. Cet histogramme représente la fréquence de chaque niveau d'intensité et sert de base à l'évaluation de toutes les valeurs de seuil possibles.
2. Évaluation des seuils candidats.
Chaque niveau d'intensité possible est considéré comme un seuil candidat. Pour un seuil donné, l'image est divisée en deux classes : l'une correspondant aux pixels dont l'intensité est inférieure ou égale au seuil, et l'autre à ceux dont l'intensité est supérieure.
3. Calcul des statistiques par classe :
Pour chacune des deux classes, son poids (la proportion de pixels) et son intensité moyenne sont calculés. Ces quantités décrivent la distribution des niveaux de gris au sein de chaque groupe.
4. Variance interclasse :
À partir des pondérations et des moyennes des deux classes, on calcule la variance interclasse, qui mesure la séparation statistique entre les deux classes. Plus cette variance est élevée, meilleure est la séparation entre l’arrière-plan et l’objet pour ce seuil.
5. Sélection du seuil optimal :
L’algorithme parcourt tous les seuils possibles et sélectionne celui qui maximise la variance inter-classes. Cette valeur correspond au seuil optimal, car elle assure la meilleure séparabilité statistique entre les deux régions de l’image.

```python
def OtsuThreshold(I):
    """Implementation of Otsu's algorithm to find the optimal threshold."""
    # 1. Compute the histogram
    hist = CalHistogram(I)
    total_pixels = I.size
    
    # Initialization of means m0 and m1
    m0 = 0
    m1 = np.sum(np.arange(256) * hist)
    w0 = 0
    w1 = np.sum(hist)
    
    # 2. Compute the optimal threshold
    max_between_class_variance = 0
    optimal_threshold = 0
    
    # Compute the between-class variance for each threshold
    for t in range(1, 256):  # Iterate over all possible thresholds (1 to 255)
        w0 += hist[t - 1]  # Proportion of pixels in group 0 (background)
        w1 -= hist[t - 1]  # Proportion of pixels in group 1 (object)
        
        # Compute class means
        m0 += (t - 1) * hist[t - 1]
        m1 -= (t - 1) * hist[t - 1]
        
        # If there are no pixels in either class, skip
        if w0 == 0 or w1 == 0:
            continue
        
        # Compute the between-class variance
        mean_diff = m0 / w0 - m1 / w1
        between_class_variance = w0 * w1 * mean_diff ** 2
        
        # Compare between-class variances
        if between_class_variance > max_between_class_variance:
            max_between_class_variance = between_class_variance
            optimal_threshold = t
    
    return optimal_threshold 
```



### Résultats

Une fois le seuil optimal obtenu à l'aide de l'algorithme d'Otsu, l'étape suivante consiste à appliquer la binarisation de l'image en utilisant cette valeur :
```python
thr_ots = lip.OtsuThreshold(img) 
_, binary_img = cv.threshold(img, thr_ots, 255, cv.THRESH_BINARY)
```

Dans ce code, ```thr_ots``` correspond au seuil calculé automatiquement, et ```binary_img``` est l'image binaire résultante, dans laquelle les pixels de l'objet se voient attribuer la valeur maximale (255) et les pixels d'arrière-plan sont mis à zéro.

Cette procédure est une méthode de seuillage simple et efficace, particulièrement performante lorsque l'arrière-plan se distingue clairement de l'objet. Sa simplicité de calcul et son efficacité sur les images à histogrammes bimodaux en font un outil pratique pour une segmentation rapide et fiable.
<img width="697" height="504" alt="image" src="https://github.com/user-attachments/assets/0a870b2b-d4ae-4b21-8448-17dc92ae6c95" />

L'algorithme d'Otsu est une méthode robuste et efficace pour le seuillage d'images en niveaux de gris, notamment lorsque l'arrière-plan et l'objet sont clairement différenciés et que l'histogramme présente une distribution bimodale. Sa simplicité et sa capacité à calculer automatiquement un seuil optimal en font une solution idéale pour les tâches de segmentation rapide, sans nécessiter de réglage manuel des paramètres.

### Limites

Cependant, cette technique présente des limitations importantes. Dans les images plus complexes — où l'arrière-plan et l'objet présentent des valeurs d'intensité similaires, ou en présence d'ombres, de gradients d'éclairage ou de bruit — la segmentation par seuillage global unique s'avère souvent inefficace. En effet, cette approche ne tient pas compte des variations d'intensité locales, susceptibles d'entraîner des erreurs de séparation des régions.

<img width="702" height="523" alt="image" src="https://github.com/user-attachments/assets/9bcca649-ff11-4a78-bcce-9934f0e8fce4" />

Un exemple de cette situation peut être observé dans l'image de la pièce : bien que l'arrière-plan soit visuellement distinct des objets, l'histogramme d'intensité montre une forte concentration sur des valeurs supérieures à 230.

Appuyez sur Entrée ou cliquez pour afficher l'image en taille réelle
<img width="623" height="309" alt="image" src="https://github.com/user-attachments/assets/58235063-18dd-49df-8027-721289bc94f8" />


Cela s'explique par la prédominance du fond blanc et des tons gris clairs présents dans l'image, ce qui empêche la méthode d'Otsu d'obtenir une séparation adéquate entre le fond et les objets.

Une solution simple consiste à supprimer explicitement la plage d'intensité correspondant à l'arrière-plan. Puisque l'arrière-plan est concentré sur des valeurs d'intensité élevées, une opération de seuillage basée sur la plage peut être appliquée pour supprimer ces pixels.

```python
img_rg, mask_rg = lip.RemoveIntensityRange(img, low=0, high=245, fill=255)
```

Dans ce cas, les valeurs d'intensité comprises entre 0 et 245 sont remplacées par la valeur 255. Cette opération réduit l'influence des régions non pertinentes et améliore le contraste entre les objets et l'arrière-plan, facilitant ainsi l'application des techniques de segmentation ultérieures.
<img width="700" height="499" alt="image" src="https://github.com/user-attachments/assets/70684522-fefa-4021-8fbc-eca3371fceff" />

Le seuillage, et en particulier la méthode d'Otsu, constitue un outil simple et efficace pour la segmentation d'images en niveaux de gris lorsqu'une séparation nette existe entre l'arrière-plan et l'objet. Cependant, sa nature globale limite ses performances dans les scènes plus complexes, où la distribution d'intensité est dominée par l'arrière-plan ou présente d'importantes variations locales. Dans de tels cas, il devient nécessaire de compléter le seuillage automatique par des stratégies supplémentaires, telles que la suppression de certaines plages d'intensité ou l'utilisation d'espaces colorimétriques plus adaptés, afin d'améliorer la séparation des régions d'intérêt.