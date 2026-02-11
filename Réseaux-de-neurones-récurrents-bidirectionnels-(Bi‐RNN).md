Les réseaux de neurones récurrents bidirectionnels (Bi-RNN) sont une évolution des réseaux de neurones récurrents (RNN) classiques, conçue pour améliorer la capacité du modèle à comprendre le contexte temporel d'une séquence de données.

Voici leurs caractéristiques principales basées sur la littérature fournie :

**1. Le Principe de Fonctionnement**
Contrairement aux RNN standards (ou aux unités LSTM/GRU classiques) qui ne traitent l'information que dans un seul sens (du passé vers le présent), les Bi-RNN traitent la séquence de données dans **deux directions simultanées** :

* 
**Une couche "Avant" (Forward) :** Elle lit la séquence dans l'ordre chronologique normal (du début à la fin), capturant les informations du passé.


* 
**Une couche "Arrière" (Backward) :** Elle lit la même séquence dans l'ordre chronologique inverse (de la fin au début), capturant les informations du futur.



**2. L'Architecture**
À chaque pas de temps , le réseau combine les résultats de ces deux couches. L'état caché final  est souvent une concaténation de l'état caché avant  et de l'état caché arrière .
Cela signifie que pour chaque point de donnée, le réseau dispose d'une vue complète du contexte : ce qui s'est passé avant et ce qui va se passer après (dans la fenêtre de données disponible).

**3. L'Intérêt pour votre projet (Hémodynamique)**
Dans le contexte de l'analyse de signaux physiologiques comme le PPG pour estimer la pression artérielle :

* Les Bi-RNN (souvent implémentés avec des unités **Bi-LSTM** ou **Bi-GRU**) permettent de fournir un "contexte temporel" plus riche au modèle.


* Cela améliore la précision de l'estimation par rapport aux modèles unidirectionnels, car la forme d'une onde à un instant  est mieux comprise si l'on connaît aussi la forme de l'onde qui suit immédiatement.



En résumé, c'est une architecture qui permet de ne pas être "aveugle" au futur immédiat lors du traitement d'une séquence enregistrée, ce qui est très puissant pour l'analyse de séries temporelles médicales.