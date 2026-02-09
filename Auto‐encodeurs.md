# Définition

Un autoencodeur est un type de réseau neuronal conçu pour apprendre une correspondance d'identité sous une contrainte de compression : il tente de reconstruire son entrée, mais en utilisant une représentation de faible dimension (l'espace latent). En d'autres termes, ce sont des  des architectures de réseaux neuronaux spécifiques conçue pour apprendre une représentation compressée des données d'entrée, appelée encodage, ou bien encore qui apprennent à reconstruire les données d'entrée par compression.

Lorsqu'un auto-encodeur fonctionne, il transforme les données d'entrée en une représentation plus compacte appelée espace latent. L'espace latent est un ensemble de variables latentes, c'est-à-dire des variables que nous ne pouvons pas observer directement, mais qui représentent des aspects importants des données originales. Par exemple, si l'entrée est une image de visage, les variables latentes pourraient inclure des informations telles que l'orientation du visage, l'éclairage ou la présence de lunettes.


Un autoencodeur se compose toujours de deux parties principales : 
* un encodeur qui transforme les données d’entrée en une représentation compacte 
* un décodeur qui utilise cette représentation pour reconstruire les données d’entrée originales. 
Les auto-encodeurs sont sont un cas particulier de modèles encodeur-décodeur[[1]](#encodeur-decodeur) et servent à reconstruire le signal d'entrée original. Leur particularité est qu'ils fonctionnent en mode non supervisé : ils ne nécessitent pas de données étiquetées pour l'apprentissage.

L'objectif d'un auto-encodeur est de découvrir les caractéristiques cachées dans les données. Cependant, sa particularité réside dans sa méthode d'apprentissage, souvent qualifiée d'auto-supervisée. Bien qu'il ne nécessite pas d'étiquettes externes, il dispose d'un objectif clair pour évaluer la qualité de ses prédictions : les données d'entrée originales. Cela permet à l'auto-encodeur d'évaluer la précision de sa reconstruction des données, ce qui est généralement impossible dans un contexte d'apprentissage non supervisé.

L'un des principaux atouts des auto-encodeurs, comparés à d'autres techniques de réduction de dimensionnalité comme l'ACP (Analyse en Composantes Principales) , réside dans leur capacité à capturer les relations non linéaires au sein des données. Ceci est rendu possible grâce à l'utilisation de fonctions d'activation non linéaires, telles que la fonction sigmoïde ou ReLU.





---
Un autoencodeur se compose de deux éléments :

<img width="416" height="164" alt="image" src="https://github.com/user-attachments/assets/3deebfbf-5000-4878-a264-5e745c204b1d" />

où:

* x : point de données d'entrée,
* z : représentation latente (compressée), k < d,
* 𝑥̂ : entrée reconstruite,
* θ : fonction d'encodage (paramétrée par les poids \theta),
* g_φ : fonction de décodage (paramétrée par les poids φ).
L'objectif global est :
<img width="318" height="68" alt="image" src="https://github.com/user-attachments/assets/e7f2327a-6d2d-44bd-abc5-1b100c99ab7d" />

## Fonction objectif (perte de reconstruction)
L'objectif fondamental d'optimisation est de minimiser l'erreur de reconstruction :

<img width="342" height="96" alt="image" src="https://github.com/user-attachments/assets/ad4b008e-2f10-4573-9fe8-3ac4a1ddbdbe" />

où

<img width="248" height="110" alt="image" src="https://github.com/user-attachments/assets/2d4d0b8a-b9bd-4e36-8d2d-529df997d51c" />

Il existe plusieurs fonctions l(x,𝑥̂ ) pour évaluer l'erreur :
* Erreur quadratique moyenne (EQM) : 
<img width="268" height="84" alt="image" src="https://github.com/user-attachments/assets/0ad3fd95-273c-4064-a943-5d97e3c84e02" />
* Erreur absolue moyenne (MAE) :
<img width="294" height="92" alt="image" src="https://github.com/user-attachments/assets/905a2ed9-db7d-4007-965b-c69813b3e67d" />

Minimiser L(θ, φ) garantit que le réseau apprend à reproduire des échantillons normaux avec une erreur minimale.



--------------------------------------------------------
# Utilisation


Les autoencodeurs peuvent être personnalisés pour différents types de données et applications :
* Données séquentielles : via RNN ou LSTM, adaptées aux textes ou aux séries temporelles.
* Images : utilisant un réseau de neurones convolutif (CNN), optimal pour les photos et les vidéos.
* Données complexes : avec des architectures hybrides ou de transformateurs.

Les autoencodeurs trouvent de nombreuses applications dans des contextes spécifiques, tels que la détection d'anomalies, le clustering et la reconstruction de caractéristiques.


## Compression des données 
Un auto-encodeur réduit la quantité d’informations nécessaires pour représenter les données, ce qui est utile pour stocker des images ou des vidéos dans un espace réduit.

## Débruitage
 Cette technique supprime le bruit des images, améliorant ainsi leur qualité. Par exemple, elle permet d’améliorer une photo prise en basse lumière.
 
 Les auto-encodeurs débruiteurs (DAE) sont une variante d'auto-encodeurs conçue pour apprendre à restaurer des données corrompues en supprimant le bruit ajouté aux entrées . Leur capacité de réduction du bruit les rend idéaux pour les tâches de prétraitement et pour la construction de représentations latentes robustes.
 
 ### Comment fonctionnent les DAE
Lors de l'entraînement, les données d'entrée sont délibérément modifiées par l'ajout de bruit (par exemple, bruit gaussien, bruit impulsionnel ou masquage de certaines parties). L'objectif n'est pas de reconstruire les données corrompues, mais de retrouver la version originale non bruitée. L'encodeur réduit les données corrompues en une représentation compressée et robuste, le décodeur reconstruit les données originales en supprimant le bruit, et l'erreur de reconstruction est mesurée en comparant la sortie avec la version originale non corrompue des données (la « vérité terrain »).

La fonction de perte évalue l'écart entre la sortie reconstruite et les données originales. Un exemple courant de fonction de perte est l'erreur quadratique moyenne (EQM) entre les données originales et les données reconstruites.


<img width="309" height="103" alt="image" src="https://github.com/user-attachments/assets/a320855a-a0eb-40b9-8692-c4542041547f" />

### Avantages des auto-encodeurs débruiteurs
Les DAE apprennent des représentations indépendantes des variations non pertinentes dans les données, ce qui les rend utiles pour travailler avec des entrées bruitées ou partiellement corrompues.

L'ajout de bruit augmente implicitement la variabilité des données d'entraînement, agissant comme une forme de régularisation qui réduit le risque de mémoriser les détails spécifiques des données. Les auto-encodeurs débruiteurs (DAE) sont utilisés pour « nettoyer » les données bruitées, telles que les images et les fichiers audio, améliorant ainsi leur qualité pour les analyses ultérieures. Les principes du débruitage ont été adoptés dans des architectures génératives avancées, comme la diffusion stable, afin de générer des images de haute qualité à partir d'entrées bruitées.




## Reconnaissance faciale
L'auto-encodeur extrait les caractéristiques essentielles des visages, simplifiant ainsi la comparaison des images.

## Détection d'anomalie
Les auto-encodeurs permettent d'identifier les anomalies, telles que les transactions frauduleuses au sein d'un système financier.

La capacité des auto-encodeurs à ne capturer que la structure essentielle des données les rend idéaux pour la détection d'anomalies .

Ils apprennent à quoi ressemble la « normalité », et lorsqu'on leur présente quelque chose qui sort de cette structure apprise, la reconstruction échoue, ce qui entraîne une erreur de reconstruction élevée.


## Auto-encodeurs variationnels
Les auto-encodeurs variationnels (VAE)[[2]](*VAE) représentent une évolution sophistiquée des auto-encodeurs, conçus non seulement pour compresser les données, mais aussi pour générer de nouveaux échantillons à partir des distributions apprises grâce aux données d'entraînement. Cela les rend particulièrement performants en tant que modèles génératifs probabilistes. Consultez le lien ci-dessus pour une discussion plus détaillée.

Contrairement aux auto-encodeurs classiques qui encodent l'entrée en un seul vecteur discret, les VAE modélisent l'espace latent comme une distribution probabiliste continue. L'espace latent est représenté par deux vecteurs :

* Moyenne (μ) : représente le centre de la distribution latente.
* Écart type (σ) : représente la variabilité autour de la moyenne.
Les VAE ne transforment pas une entrée en un point unique de l'espace latent, mais en une distribution, ce qui permet une génération de données plus diversifiée. Une fois entraîné, un VAE peut échantillonner de nouveaux points dans l'espace latent à l'aide d'une distribution normale standard. Grâce à la distribution probabiliste apprise, les échantillons nouvellement générés sont cohérents avec la distribution originale des données d'entraînement.

<img width="650" height="343" alt="image" src="https://github.com/user-attachments/assets/25b3fb2f-119d-494f-adf0-120eb8debdf1" />


## Avantages des VAE
Les VAE peuvent générer de nouvelles données conformes à la distribution originale, ce qui est utile pour des applications telles que la génération d'images, de signaux et de textes. Grâce à la continuité de l'espace latent, les VAE permettent l'interpolation entre deux points de cet espace, assurant ainsi des transitions fluides entre les données. Des variantes comme les VAE conditionnels permettent de contrôler les caractéristiques des échantillons générés en fournissant des entrées conditionnelles supplémentaires.

----------------------------------------------------------------------------
# Entrainement

## Facteurs clés dans la conception d'un auto-encodeur

### La taille du goulot d'étranglement 
La taille du goulot d'étranglement (ou code) détermine le degré de compression des données. Un code trop volumineux peut conduire à une reconstruction quasi parfaite, mais au risque de perdre tout avantage en termes de compression. À l'inverse, un code trop petit risque de ne pas contenir suffisamment d'informations pour une bonne reconstruction.
De plus, augmenter la profondeur de l'auto-encodeur permet au modèle de capturer des motifs plus complexes, mais peut ralentir l'entraînement. Ensuite, les couches de l'encodeur réduisent progressivement le nombre de nœuds, jusqu'à atteindre un minimum au niveau du goulot d'étranglement. Enfin, les couches du décodeur augmentent le nombre de nœuds pour restaurer les données dans leur forme originale. En conclusion, le choix de la fonction de perte dépend du type de données et de l'application.




--------------------------------------------------------

# Bibliographie
Autoencoders for Anomaly Detection, Roshmita Dey, 2025](https://medium.com/@roshmitadey/autoencoders-for-anomaly-detection-215dd7db59ae)

["Introduction to Autoencoders with TensorFlow and Keras", 
Francesco Franco, 28 janvier 2026](https://pub.aimind.so/introduction-to-autoencoders-with-tensorflow-and-keras-d750c851054e)



<a id="encodeur-decodeur"></a>[1] 
<details> 
<summary>Les encodeur-décodeur</summary>
Cependant, tous les modèles encodeur-décodeur ne sont pas des autoencodeurs.
Un modèle encodeur-décodeur est une architecture flexible utilisée dans de nombreuses applications d'apprentissage profond. Dans ce type de modèle, l'encodeur extrait les caractéristiques essentielles de l'entrée, tandis que le décodeur génère une sortie à partir de ces caractéristiques. 
<b>Contrairement aux auto-encodeurs, la sortie n'est pas nécessairement une copie de l'entrée.</b>

Par exemple, dans la traduction automatique (modèles séquence-à-séquence, seq2seq), l'encodeur transforme une phrase dans une langue (par exemple, l'italien) en une représentation latente, que le décodeur utilise pour générer la traduction dans une autre langue (par exemple, l'anglais).

Dans les modèles de segmentation d'images comme U-Net, l'encodeur extrait les caractéristiques de l'image (par exemple, les contours ou les textures), tandis que le décodeur les utilise pour construire des masques de segmentation qui identifient des objets spécifiques dans l'image. Dans ces cas, les modèles encodeur-décodeur sont entraînés de manière supervisée, à l'aide de données étiquetées. Pour la segmentation d'images, le modèle apprend en comparant ses prédictions (masques générés) aux masques fournis par des experts.
</details>

<a id="VAE"></a>[2] ["An Introduction to Variational Autoencoders (VAEs)", Francesco Franco, Apr 22, 2025](https://medium.com/h7w/an-introduction-to-variational-autoencoders-vaes-305bacb75fbb)