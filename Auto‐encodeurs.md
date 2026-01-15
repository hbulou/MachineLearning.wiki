# Définition

Un autoencodeur est un type de réseau neuronal conçu pour apprendre une correspondance d'identité sous une contrainte de compression : il tente de reconstruire son entrée, mais en utilisant une représentation de faible dimension (l'espace latent).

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
## Détection d'anomalie
Cette capacité à ne capturer que la structure essentielle des données rend les auto-encodeurs idéaux pour la détection d'anomalies .

Ils apprennent à quoi ressemble la « normalité », et lorsqu'on leur présente quelque chose qui sort de cette structure apprise, la reconstruction échoue, ce qui entraîne une erreur de reconstruction élevée.





--------------------------------------------------------

# Bibliographie
Autoencoders for Anomaly Detection, Roshmita Dey, 2025](https://medium.com/@roshmitadey/autoencoders-for-anomaly-detection-215dd7db59ae)