# Les 5 composantes de l'apprentissage par renforcement


Chaque problème d'apprentissage par renforcement peut être décomposé en cinq composantes essentielles.
## L'agent
L' agent est l'apprenant et le décideur. C'est l'entité que nous essayons d'éduquer.

* Analogie : Le chien est l’agent. Son but est de déterminer comment obtenir le plus de friandises.
* En pratique : un agent est un logiciel. Il peut s’agir de l’IA qui contrôle un personnage de jeu vidéo, d’un bras robotisé qui apprend à saisir des objets ou d’un algorithme qui apprend à investir en bourse.

## L'environnement
L' environnement est le monde dans lequel l'agent opère et interagit.

* Analogie : le salon représente l’environnement. Cela inclut tout ce qui se trouve en dehors de l’agent lui-même : le sol, l’air et vous (le formateur).
* En pratique : l’environnement est la simulation ou la réalité dans laquelle se déroule la tâche. Pour une IA de jeu, il s’agit du jeu lui-même. Pour un robot, il s’agit du monde physique. L’agent ne peut pas contrôler les règles de l’environnement ; il ne peut qu’agir au sein de celui-ci.

## L'État (S)
Un état est une photographie de l'environnement à un instant précis. Il s'agit de la situation particulière dans laquelle se trouve l'agent.

* Analogie : Un état est celui du chien debout qui entend l’ordre « Assis ». Un autre état est celui du chien qui s’est assis avec succès.
* En pratique : un état représente l’ensemble des informations pertinentes dont l’agent a besoin pour prendre une décision. Il peut s’agir de la position de toutes les pièces sur un échiquier, des données en pixels d’un écran de jeu vidéo ou encore de la position et de la vitesse actuelles d’une voiture autonome.

## L'action (A)
Une action est l'un des mouvements possibles que l'agent peut effectuer. L'ensemble de tous les mouvements possibles à partir de tous les états est appelé l' espace d'actions .

* Analogie : À partir de l'état « debout », les actions possibles du chien sont de s'asseoir, de se coucher, d'aboyer ou de ne rien faire du tout.
* En pratique : pour un jeu vidéo simple, l’espace d’action pourrait se limiter à « gauche », « droite », « haut » et « bas ». Pour un robot, il pourrait s’agir de la tension précise à appliquer à un moteur.

## La Récompense (R)
La récompense correspond au retour d'information que l'environnement fournit à l'agent après qu'il a effectué une action. Il s'agit d'un signal numérique indiquant à l'agent la pertinence ou l'échec de sa dernière action.

* Analogie : La friandise est une récompense positive (+1). Si le chien aboie au lieu de s’asseoir, vous pouvez ne pas lui donner de friandise (récompense neutre de 0) ou dire « Non ! » (récompense négative de -1).
* En résumé : l’unique objectif de l’agent est de choisir les actions qui maximiseront sa récompense cumulée totale au fil du temps. C’est le principe fondamental de l’apprentissage par renforcement.

# La boucle d'apprentissage : tout relier
Ces composants fonctionnent tous ensemble dans un cycle continu appelé boucle agent-environnement .
<img width="720" height="560" alt="image" src="https://github.com/user-attachments/assets/cc1347ea-d934-416c-a081-f1a19d0cf640" />

1. L' agent observe l' état actuel (St​) de l' environnement .
2. En fonction de cet état, l'agent choisit une action (At​).
3. L' environnement reçoit l'action. Sa situation interne change et il passe à un nouvel état (St+1).
4. L' environnement accorde à l'agent une récompense (Rt+1) pour l'action qu'il a entreprise.
5. L'agent utilise cette expérience (la transition de l'ancien état au nouveau et la récompense reçue) pour mettre à jour sa stratégie.
6. La boucle se répète.

Surtout, l'objectif de l'agent n'est pas seulement d'obtenir la prochaine récompense, mais de maximiser la somme totale de toutes les récompenses futures . C'est pourquoi un agent d'apprentissage par renforcement peut choisir une action offrant une faible récompense immédiate si elle lui permet d'obtenir ultérieurement une récompense encore plus importante. Il apprend ainsi à privilégier une vision à long terme.

# En quoi le RL est-il différent ?
* Pas de corrigé : contrairement à l’apprentissage supervisé, l’environnement n’indique pas à l’agent l’action « correcte ». Il fournit uniquement un signal de récompense, et l’agent doit déterminer par lui-même, par essais et erreurs , quelles actions mènent aux meilleures récompenses .
* Gratification différée : la récompense d’un coup brillant peut se faire attendre. Aux échecs, la récompense ultime est la victoire, qui n’intervient qu’à la fin. L’agent doit apprendre à relier ses actions à ces conséquences différées.
* Exploration : Pour trouver les meilleures stratégies, l’agent doit explorer son environnement. Cela signifie qu’il doit parfois entreprendre des actions dont il ignore encore l’efficacité, simplement pour observer les conséquences. Il en résulte un compromis fondamental entre l’exploration de nouvelles possibilités et l’exploitation de stratégies éprouvées.

# Conclusion
L'apprentissage par renforcement est un cadre puissant pour entraîner des agents intelligents à résoudre des problèmes complexes. En comprenant ses composantes essentielles — l' agent qui tente de maximiser ses récompenses en agissant dans différents états de son environnement — vous disposez des bases nécessaires pour comprendre même les systèmes d'apprentissage par renforcement les plus avancés, de l'IA ludique à la robotique de nouvelle génération.

# Bibliographie
["What is Reinforcement Learning? A Beginner’s Guide to Agents and Rewards
Reinforcement Learning (RL) — Agents, Actions & Rewards explained."
Christian Bernecker, 15 octobre 2025]
(https://christianbernecker.medium.com/what-is-reinforcement-learning-a-beginners-guide-to-agents-and-rewards-f95f26c61ca0)