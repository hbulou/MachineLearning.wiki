L'innovation desLSTM réside dans le fait qu'il s'agit d'une une architecture spécialisée conçue spécifiquement pour résoudre le problème de mémoire du RNN classique.
 Au lieu d'une unité simple, le LSTM utilise une cellule mémoire ($C_t$) qui agit comme un "tapis roulant" transportant l'information à travers le temps sans dégradation majeure.

Un système de Portes (Gating) régule le flux d'information grâce à trois portes distinctes :
* Porte d'oubli (Forget gate) : Décide quelle information du passé doit être effacée.
* Porte d'entrée (Input gate) : Décide quelle nouvelle information doit être stockée dans la cellule mémoire.
* Porte de sortie (Output gate) : Décide quelle information doit être envoyée vers la couche suivante.

Le RNN est l'architecture de base, capable de traiter des séquences courtes. Le LSTM est une version évoluée et plus complexe du RNN, capable de "choisir" ce qu'il doit retenir ou oublier sur de longues périodes, ce qui le rend bien plus performant pour l'analyse de signaux physiologiques complexes comme le PPG.