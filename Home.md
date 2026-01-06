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

# Bibliographie
* [Siromer, "3 Different Ways to Detect Objects in Python", ](https://medium.com/@siromermer/3-different-ways-to-detect-objects-in-python-e02e710dd152)
