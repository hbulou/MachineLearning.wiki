Les Réseaux de Neurones Récurrents (RNN) sont une famille de réseaux de neurones spécifiquement conçus pour traiter des données séquentielles, comme les séries temporelles physiologiques (ex: le signal PPG).

* **La notion de Mémoire :** Contrairement aux réseaux de neurones classiques (Feedforward ou MLP) qui estiment la sortie uniquement à partir du vecteur d'entrée actuel (sans tenir compte de l'histoire), les RNN possèdent des connexions qui forment un cycle dirigé. Cela leur permet de conserver des informations sur les états passés et d'apprendre des motifs temporels dans les données.


* **Le problème du "Vanishing Gradient" :** Les RNN traditionnels souffrent d'un problème technique majeur appelé "disparition du gradient", ce qui limite leur capacité à apprendre des dépendances sur de longues périodes.


* **Les variantes avancées (LSTM et GRU) :** Pour pallier ce problème, des variantes plus complexes ont été développées et sont utilisées dans l'état de l'art actuel :

>* **LSTM (Long Short-Term Memory) :** Ces unités utilisent une "cellule mémoire" et un système de trois portes (entrée, sortie, oubli) pour contrôler le flux d'information et retenir les dépendances à long terme.


>* **GRU (Gated Recurrent Unit) :** Il s'agit d'une version simplifiée du LSTM qui ne comporte que deux portes (mise à jour et réinitialisation) et pas de cellule mémoire séparée, ce qui les rend moins coûteux en calcul tout en restant très performants.