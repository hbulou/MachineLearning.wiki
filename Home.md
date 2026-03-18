
[Les outils IA](https://github.com/hbulou/MachineLearning/wiki/Les-outils-IA)
-------

L'apprentissage automatique se décline en trois paradigmes. 
* En apprentissage supervisé, on fournit à l'ordinateur un ensemble de données étiquetées, comme un professeur fournit un corrigé. 
* En apprentissage non supervisé, on lui fournit des données non étiquetées et on lui demande de découvrir par lui-même des modèles cachés.
* En [apprentissage par renforcement (RL)](https://github.com/hbulou/MachineLearning/wiki/Apprentissage-par-renforcement). Le RL ne consiste pas à apprendre à partir d’un ensemble de données statiques ; il s’agit d’apprendre par l’interaction active et le retour d’information. C’est ce qui se rapproche le plus de la façon dont les humains et les animaux apprennent dans le monde réel, par essais et erreurs.


------
* [Auto‐encodeurs](https://github.com/hbulou/ObjectDetection/wiki/Auto%E2%80%90encodeurs)
* [Clustering (regroupement)](https://github.com/hbulou/ObjectDetection/wiki/Clustering-(regroupement))
* [Architectures de modèle pour la détection d'objets sur des images](https://github.com/hbulou/ObjectDetection/wiki/Architectures-de-mod%C3%A8le-pour-la-d%C3%A9tection-d'objets-sur-des-images)
* [Réseaux de neurones récurrents (RNN)](https://github.com/hbulou/MachineLearning/wiki/R%C3%A9seaux-de-Neurones-R%C3%A9currents-(RNN))
* [Réseaux de neurones récurrents bidirectionnels (Bi‐RNN)](https://github.com/hbulou/MachineLearning/wiki/R%C3%A9seaux-de-neurones-r%C3%A9currents-bidirectionnels-(Bi%E2%80%90RNN))
* [Le Long Short-Term Memory (LSTM)](https://github.com/hbulou/MachineLearning/wiki/Le-Long-Short%E2%80%90Term-Memory-(LSTM))
* [Apprentissage par enforcement](https://github.com/hbulou/MachineLearning/wiki/Apprentissage-par-renforcement)
* [Les prévisions temporelles](https://github.com/hbulou/MachineLearning/wiki/Pr%C3%A9visions-temporelles)

# Les modèles d'apprentissage automatique
- les réseaux neuronaux profonds 
- les méthodes d'ensemble (comme XGBoost et les forêts aléatoires)

# Les CNN

[Convolutional Neural Networks (CNNs)](https://medium.com/@kiranvutukuri/44-convolutional-neural-networks-cnns-a8c98e0ca170)

# Gestion des données manquantes

[XGBoost](https://medium.com/@roshmitadey/how-xgboost-handles-missing-values-8744032176d2)

# Les architectures

[Les auto-encodeurs](https://github.com/hbulou/MachineLearning/wiki/Auto%E2%80%90encodeurs)

# La segmentation

## Ressources à lire

* [Segmentation avec U-Net : "U-net Medical Segmentation with TensorFlow and Keras (Polyp segmentation)"](https://eranfeit.net/u-net-medical-segmentation-with-tensorflow-and-keras-polyp-segmentation/)
* [UNet PyTorch Tutorial: Build a Segmentation Model, 2026](https://medium.com/image-segmentation-tutorials/unet-pytorch-tutorial-build-a-segmentation-model-eb62e8525b75)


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




----------------------------------------------------------------------------------------------------------
# Liens utils
[Comment créer des prompts efficaces : guide du débutant](https://www.francenum.gouv.fr/guides-et-conseils/intelligence-artificielle/generation-de-contenus-texte-image-son-video/comment-0)

# A lire

[Introduction to Learning Theory](https://medium.com/@kdwaMachineLearning/introduction-to-learning-theory-a23438bee45b)