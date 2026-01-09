# Architectures de modèle pour la détection d'objets sur des images
## Détecteurs à un seul étage : YOLO, SSD
YOLO est un modèle de détection d'objets très populaire. Ces principaux attraits sont :
* sa **rapidité** car YOLO est un détecteur à une seule étape : tout est réalisé par un seul réseau neuronal. En une seule passe, les informations relatives à la boîte englobante et à l’étiquette sont générées.
Le réseau de neurones convolutif (CNN) extrait les caractéristiques et génère des cartes de caractéristiques, et la tête de détection effectue toutes les prédictions.
* sa facilité d'entrainement grâce à Ultralytics. Il suffit de choisir un jeu de données sur Internet (Kaggle, Roboflow, GitHub), d'installer Ultralytics, puis d'entraîner le modèle. En moins de 50 lignes de code, vous pouvez entraîner un modèle YOLO sur un jeu de données personnalisé (cf l'articel ["Pipeline For Training Custom YOLO Object Detection Models"](https://visionbrick.com/pipeline-for-training-custom-yolo-object-detection-models/?source=post_page-----e02e710dd152---------------------------------------)). 

SSD est un autre détecteur à une seule étape. SSD détecte les objets à partir de cartes de caractéristiques multi-échelles : la détection s'effectue sur des cartes de caractéristiques à haute et basse résolution. SSD est un modèle de détection d'objets quelque peu obsolète. Il existe différents modèles de SSD :

| Nom           | Taille des images | Vitesse     |Utilisation      | 
|---------------|:-----------------:|:-----------:|:---------------:|
| SSD300        | 300x300           | rapide      | general         |
| SSD512        | 512x512           | moyen       | plus précis     |
| SSD-MobileNet | 300x300           | très rapide | Mobile/Rasp. Pi |



## Détecteurs en deux étapes : Fast R-CNN, Faster R-CNN
Comme son nom l'indique, ce processus comporte deux étapes distinctes :  
* La première, appelée proposition de régions, consiste à détecter les régions susceptibles de contenir des objets. 
* La seconde étape consiste à détecter les objets à partir de ces régions proposées.

Les détecteurs à deux étages, du fait de leur fonctionnement en deux étapes, ne conviennent pas aux applications en temps réel. Ils présentent toutefois un avantage important : la détection de petits objets.
Le réseau de neurones convolutif (CNN) extrait les caractéristiques, et le réseau pyramidal de caractéristiques ( FPN ) génère des cartes de caractéristiques à différentes échelles. La détection est effectuée sur des cartes de caractéristiques de petite et de grande taille (largeur × hauteur), et les petits objets sont détectés plus efficacement sur les cartes de caractéristiques de grande taille .

Pour un exemple expliquant comment entraîner des modèles de détection d'objets Faster R-CNN sur n'importe quel jeu de données, cf ["Pipeline for Training Faster R-CNN Object Detection Models with PyTorch"](https://visionbrick.com/pipeline-for-training-custom-faster-rcnn-object-detection-models-with-pytorch/?source=post_page-----e02e710dd152---------------------------------------)

## Détecteurs à transformateur : DETR (DEtection TRansformer)
Les architectures des détecteurs à un étage et à deux étages présentent des similitudes. 
En revanche, les "transformers" sont des détecteurs avec une architecture très différente.

Il existe toujours des réseaux de neurones convolutifs (CNN) pour l'extraction de caractéristiques. Outre ces réseaux, on trouve des encodeurs et des décodeurs. En termes simples, l'encodeur apprend la structure globale de l'image (relations entre ses différentes zones, couche d'auto-attention) à partir de ces caractéristiques, et le décodeur transforme ces caractéristiques apprises pour effectuer des prédictions : la classe et la boîte englobante. 

Pour un exemple d'entraînement des modèles de détection d'objets DETR sur n'importe quel jeu de données, cf ["Pipeline for Training DETR Object Detection Models"](https://visionbrick.com/pipeline-for-training-detr-object-detection-models/?source=post_page-----e02e710dd152---------------------------------------)

# La segmentation
La segmentation d'image est le processus de partitionnement d'une image en régions significatives (segments) — par exemple, séparer le premier plan de l'arrière-plan, isoler des objets ou diviser une image en zones de couleur ou de texture similaires. Une technique classique et relativement simple de segmentation est le clustering K-means appliqué dans l'espace des couleurs (ou des caractéristiques).

## Le clustering K-means [[Feit1]](#Feit2) 
L'algorithme K-means est un algorithme d'apprentissage automatique non supervisé largement utilisé pour le regroupement de points de données. 
Il partitionne les données en K groupes en attribuant les points au centroïde le plus proche et en mettant à jour ces centroïdes de manière itérative.
Il demeure l'une des techniques les plus simples et efficaces pour la segmentation d'images par couleur .
Facile à mettre en œuvre et peu gourmand en ressources de calcul, il constitue un excellent point de départ pour quiconque s'initie à la vision par ordinateur et au clustering.
Bien que les méthodes de segmentation modernes s'appuient désormais sur des architectures d'apprentissage profond telles que U-Net , Mask R-CNN ou SAM2 , l'algorithme des k-moyennes reste une base précieuse pour le prototypage rapide et l'exploration de données.

##  Segment Anything (SAM) [[Feit2]](#Feit2) 

SAM est un modèle de base pour la segmentation d’images capable de générer des masques pour presque n’importe quel objet avec un minimum d’instructions. Il est conçu pour la généralisation : il peut segmenter n'importe quel objet dans une image, même ceux qu'il n'a jamais vus lors de l'entraînement, à l'aide d'instructions simples ou d'une génération de masques entièrement automatique.

Au cœur de SAM se trouve une architecture Vision Transformer (ViT) performante qui encode les images en cartes de caractéristiques riches.
De plus, un encodeur d'invites et un décodeur de masques légers permettent de guider le modèle à l'aide de points, de boîtes ou de régions grossières, ou encore de se passer complètement de toute invite et de laisser le générateur de masques automatique proposer des masques de haute qualité pour l'ensemble de la scène.

SAM est intéressant pour la pratique car au lieu de créer un nouveau modèle de segmentation pour chaque ensemble de données ou catégorie d'objets, vous pouvez initialiser des masques robustes avec SAM, puis les affiner uniquement là où c'est nécessaire.
C'est un atout majeur pour le prototypage rapide, l'étiquetage des données et les tâches en aval telles que la pré-segmentation médicale, le nettoyage des catalogues de vente au détail, la perception robotique, l'analyse géospatiale et les outils créatifs.

# La réduction de dimensionalité
La réduction de dimensionnalité est une technique de machine learning et d'analyse de données qui consiste à réduire le nombre de variables (colonnes) d'un jeu de données tout en conservant le maximum d'informations pertinentes.

Imaginez que vous essayiez de décrire une personne : au lieu d'utiliser 100 critères (taille des doigts, couleur de chaque mèche de cheveux, etc.), vous n'en gardez que 5 essentiels (taille, poids, âge, couleur des yeux, métier). Vous avez réduit la "dimension", mais vous savez toujours de qui on parle.


## Pourquoi est-ce utile ?
Le passage d'un grand nombre de variables à un petit nombre permet de résoudre plusieurs problèmes :
* Lutter contre le "Fléau de la Dimension" (Curse of Dimensionality) : Plus il y a de dimensions, plus les données deviennent "éparses", ce qui rend les algorithmes de calcul très lents et moins précis.
* Visualisation : L'être humain ne peut visualiser des données que sur 2 ou 3 dimensions (graphiques 2D ou 3D). Réduire les données permet de "voir" des structures cachées.
* Compression : Moins de données signifie moins de stockage et un entraînement plus rapide des modèles.
* Suppression du bruit : En ignorant les variables insignifiantes, on améliore souvent la qualité de l'analyse.

## Les deux approches principales
Il existe deux manières majeures de réduire les dimensions :
1. La Sélection de Variables (Feature Selection)
On choisit de garder les meilleures variables et de supprimer les autres.
>Exemple : Pour prédire le prix d'une maison, on garde la "surface" et le "quartier", mais on supprime la "couleur des rideaux".
2. L'Extraction de Caractéristiques (Feature Extraction)
On crée de nouvelles variables (latentes) qui sont des combinaisons des anciennes.
>Exemple : Au lieu de garder "longueur" et "largeur" séparément, on crée une nouvelle variable "Superficie".

## Les principaux algorithmes 

| Technique                               | Type                | Cas d'usage                                                         |
|-----------------------------------------|---------------------|---------------------------------------------------------------------|
|PCA (Analyse en Composantes Principales) | Linéaire            | Le standard pour simplifier les données tout en gardant la variance |
|t-SNE / UMAP                             | Non-linéaire        | Excellent pour la visualisation (créer des clusters de points en 2D)|
|LDA (Linear Discriminant Analysis)       | Supervisé           | Utilisé pour maximiser la séparation entre différentes classes.     |
|Auto-encodeurs                           | Réseaux de neurones | Pour des relations très complexes et compresser des images/sons.    |

[cf](https://gemini.google.com/app/09c86ec643dbd33f)

### UMAP (Uniform Manifold Approximation and Projection)[[Dey]](#Dey)

MAP est un algorithme de réduction de dimensionnalité non linéaire basé sur des concepts mathématiques avancés issus de la topologie et de la théorie des variétés. Bien que les mathématiques sous-jacentes soient sophistiquées, l'intuition est simple :

Les données de grande dimension se situent sur une variété de dimension inférieure.

UMAP tente de capturer sa véritable structure dans un espace réduit, tout en conservant que les points proches les uns des autres dans un espace de grande dimension le restent également dans l'espace réduit.

Concrètement, UMAP vous aide à transformer des ensembles de données complexes en visualisations 2D ou 3D significatives et en représentations compactes.
<img width="697" height="399" alt="image" src="https://github.com/user-attachments/assets/3178a81e-671f-449b-a626-6cbb47d61446" />

UMAP excelle dans des scénarios tels que :
* Visualisation d'embeddings de grande dimension (par exemple, BERT, encodeurs d'images, vecteurs clients)
* Le prétraitement pour le clustering UMAP → DBSCAN/HDBSCAN est une combinaison puissante
* Accélérer les modèles d'apprentissage automatique : la réduction de dimensionnalité peut considérablement diminuer le temps d'entraînement.
* Détection d'anomalies : les valeurs aberrantes deviennent faciles à repérer en 2D/3D.
* Bioinformatique et génétique : UMAP est désormais largement utilisé pour analyser les données de séquençage d'ARN de cellules uniques.


# Bibliographie
* [Siromer, "3 Different Ways to Detect Objects in Python", ](https://medium.com/@siromermer/3-different-ways-to-detect-objects-in-python-e02e710dd152)
* [Feit1]<a name="Feit1"></a> [Eran Feit, Python Image Segmentation Made Easy with OpenCV and K-means Algorithm
](https://eranfeit.net/python-image-segmentation-made-easy-with-opencv-and-k-means-algorithm/)
* [Feit2]<a name="Feit2"></a> [Eran Feit, Segment Anything Tutorial: Fast Auto Masks in Python](https://medium.com/image-segmentation-tutorials/segment-anything-tutorial-fast-auto-masks-in-python-c3f61555737e)
* [Dey]<a name="Dey"></a> [Roshmita Dey, UMAP: The Fast, Powerful Technique Behind Modern Dimensionality Reduction](https://medium.com/@roshmitadey/umap-the-fast-powerful-technique-behind-modern-dimensionality-reduction-1d12ed341c75)


