Les Réseaux de Neurones Récurrents (RNN) sont une famille de réseaux de neurones spécifiquement conçus pour traiter des données séquentielles, comme les séries temporelles physiologiques (ex: le signal PPG).

* **La notion de Mémoire :** Contrairement aux réseaux de neurones classiques (Feedforward ou MLP) qui estiment la sortie uniquement à partir du vecteur d'entrée actuel (sans tenir compte de l'histoire), les RNN possèdent des connexions qui forment un cycle dirigé. Cela leur permet de conserver des informations sur les états passés et d'apprendre des motifs temporels dans les données.
Leur structure contient une boucle de rétroaction simple qui lui permet d'utiliser l'information du pas de temps précédent ($t-1$) pour calculer l'état actuel ($t$).


* **Le problème du "Vanishing Gradient" :** Les RNN traditionnels souffrent d'un problème technique majeur appelé "disparition du gradient", ce qui limite leur capacité à apprendre des dépendances sur de longues périodes. Cela signifie qu'il perd rapidement l'information lorsqu'il traite de longues séquences. Il a du mal à apprendre des dépendances temporelles éloignées (par ex


* **Les variantes avancées (LSTM et GRU) :** Pour pallier ce problème, des variantes plus complexes ont été développées et sont utilisées dans l'état de l'art actuel :

>* **LSTM (Long Short-Term Memory) :** Ces unités utilisent une "cellule mémoire" et un système de trois portes (entrée, sortie, oubli) pour contrôler le flux d'information et retenir les dépendances à long terme.


>* **GRU (Gated Recurrent Unit) :** Il s'agit d'une version simplifiée du LSTM qui ne comporte que deux portes (mise à jour et réinitialisation) et pas de cellule mémoire séparée, ce qui les rend moins coûteux en calcul tout en restant très performants.

# Bibliographie

## Référence fondatrice des RNN (historique)

* référence générale sur les RNN :
<pre>
Rumelhart, Hinton & Williams (1986)
Learning representations by back-propagating errors
Nature, 323, 533–536.
</pre>
C’est l’article fondateur du backpropagation, base de l’entraînement des RNN.


## Référence GRU
<pre>
Cho et al. (2014)
Learning Phrase Representations using RNN Encoder–Decoder for Statistical Machine Translation
EMNLP 2014.
</pre>
C’est l’article qui introduit le GRU.
