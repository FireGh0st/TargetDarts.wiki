# TargetDarts
TargetDarts est une expérience de réalité virtuelle où l'utilisateur incarne un joueur de fléchettes grâce à un casque et une manette. <br>
Le joueur vise une cible avec la manette et essaye de faire le plus de points possible.

## Membres de l'Equipe
Tous les membres de l'équipe sont à l'UQAC suite à un [programme d'entente](https://www.epita.fr/2011/02/24/lepita-elargit-son-reseau-inte/) entre leur école en France, l'EPITA, et l'université du Québec à Chicoutimi
Voici la liste des membres, leurs Github personnel, leurs Linkedin et leurs codes permanent a l'UQAC 

| Prénom  | NOM       | CODE PERMANENT UQAC |
|---------|-----------|---------------------|
| [Lilian](https://github.com/FireGh0st)| [HATTON](https://www.linkedin.com/in/lilian-hatton/)    | HATL17120400        |
| [Clément](https://github.com/Poperinghe) | [POCHART](https://www.linkedin.com/in/clement-pochart-482741262/)   | POC05020400         |
| [TALVIN](https://github.com/Epsilon78)  | [ACKBARALY](https://www.linkedin.com/in/talvin-ackbaraly-533471268/) | ACKT17120400        |

### Expériences passée
L'EPITA propose lors de sa première année du cycle préparatoire, un cours de "Nouvelles Technologies et Société" contenant une partie sur la réalité virtuelle et augmentée.<br>
C'est dans ce contexte que nous avons découvert pour la première fois le développement en informatique spatiale.<br>
Nous avons, avec succès, implémenté par équipe de 2 sur téléphone une application de réalité augmentée où l'utilisateur devait viser des cibles qui apparaissait autour de lui. Chaque équipe était libre de rajouter des fonctionnalités supérieure.

## Fonctionnalités
* Fléchette 
* Lancement de la fléchette
* “**Collant**” de la fléchette
* Cible
* Cible mouvante
* Vent
* Score **réaliste**
* Environnement
* (Easter egg pistolet lancement de flechette)


## Objectif de développement
Lors de ce projet, notre professeur, [Damien Brun](https://www.damienb.run/), nous a demandé d'anticiper l'avancement de notre projet.
La coche indique si la date a été respecté.
### Version Alpha (11/03/2024)
Fonctionnement du système principal:
- [x] Création de l’environnement
- [x] Gestion de la cible 
- [x] Lancement du projectile
- [x] Physique du projectile

### Version Bêta (01/04/2024)
Mode de jeu:
- [x] Score basique
- [x] Vent
- [x] Cible Mouvante


## Suivi du développement
### Alpha
#### Contributions Passées
Création d’un environnement comportant:
- Murs
- Cible
- Marque pour placement du joueur: simplicité accrue

Création des fléchettes et de leurs physiques:
- Ajout d’un capsule collider (juste pour collisions autres qu’avec la pointe)
- Création d’un rigid body “component” + ajustements des paramètres pour un tir plus réel: poids, mais aussi surtout “angular drag” pour un vol droit de la fléchette
- Application d’un modèle 3D en forme de fléchette !
- Ajustement du “grab” du rigid body
  - Angle de grab pour une prise en main plus “naturelle”
  - Lors du grab la fléchette se “téléporte” directement dans la main” du joueur, il n’y a donc pas d’interaction supplémentaire de sa part a faire
- Arrêt de la physique de la fléchette si collisionne murs/cible (comme “planté”)

#### Contributions Futures

Il n’était pas prévue d’implémenter les points suivants mais après mûres réflexion il sont nécessaires et aurait dû être implémenté pour la version Alpha : 
- Non-récupération de la fléchettes sur le sol si elle est “planté”
- Non-déplacement de la fléchette dans la main grâce au joystick (nous avons cherché mais pas encore trouver comment faire, des recherches approfondies reste à faire)

Pour la bêta nous devons encore implémenter pour suivre l’avancement prévu du projet:
- Système de score basique (ajout de points lorsque la fléchettes touche la cible)  
- Cible mouvante
- Système de vent
- Nouveau : menu de paramètres pour la gestion du score (remise a 0), de la cible mouvante et du vent (activation, vitesse et mode aléatoire)

### Bêta
#### Contributions Passées
- La fléchette est maintenant ré-utilisable après avoir été “planté”
- Le système de collision avec les fléchettes et la cible a dû être entièrement repensé, on utilisé
des raycast cela créait des problèmes nous avons donc repenser le système avec l’utilisation de
collider 3D
- Un système de vent a été ajouté (configurable par l’utilisateur), celui-ci applique une force dans
une zone donnée sur la fléchette afin de rajouter de la difficulté. Le problème de collision est
apparu ici, car la fléchette se plantait dans la zone qui n’était qu’un trigger.
- Lors de l’Alpha nous nous sommes rendu compte qu’il serait bien d'ajouter des panneaux afin
que l’utilisateur puisse configurer le jeu dans le jeu. Nous avons donc ajouté 3 panneaux:
 - configuration du vent, debug et cible (gestion de la cible et du score). 
- Nous ne savons toujours pas pourquoi mais lors du développement les panneaux ont disparu et nous avons dû les refaire,
ils sont mieux pensés que la 1er fois. (Ce n’est pas un rollback sachant que certain élément
ajouté après sont eux restés)
- Pour la bêta nous devions, normalement, implémenter un système de score basique consistant
seulement à l'ajout d’un score fixe si le joueur touche la cible ou pas. Cependant cet objectif
oublié la ténacité d’esprit de certains membres du groupe.
- Le score est donc calculé pour respecter les règles du vrai jeu de fléchettes avec les
multiplicateurs et les points en fonction d’où la fléchette atterrit sur la cible. 
 - Ce système utilise plusieurs concepts mathématiques comme les coordonnées polaires par exemple. Le
découpage de la cible fait lors de l’Alpha n’a donc été d’aucune utilité au vu de la nouvelle
méthode employée.
- Le dernier point que nous devions ajouté est le système de cible mouvante, l’implémentation de celui-ci posant problème quant à la gestion du score de façon non relative géographiquement. 
 - Le système de score a donc été pensé de façon relative au centre de la cible, il nous a donc “suffit”
de déplacer la cible et le “pointeur” du centre de la cible de la même manière afin de garder un
système de score fonctionnel. 
 - Il fallait aussi faire que les fléchettes planté sur la cible se déplace avec elle et non s'arrête simplement dans le vide


**Le jeu est actuellement jouable et dépasse les attendus de la bêta a l’heure actuelle**, peu de
bugs ont été trouvés et nous avons impatience des tests de lundi pour voir si des améliorations
peuvent être faites.

Lorsque les fléchettes sont attachées à la cible: leur taille est assimilée à celle de leurs parents
(cible) ce qui les déforme

#### Contributions Futures
Les améliorations sont:
- Non déplacement de la fléchette dans la main
- Problème de déformation des fléchettes
- Améliorations possiblement donné lors du cours
Les ajouts pour la dernière version:
- Décorations
- Easter Eggs

### Release

- Décorations (bar, assets)
- Déformation de la fléchette sur le mur
- Ajustement du poids de la fléchette
- Easter Egg

Le projet peut-être considérer comme fini tel quel


***


 _EpiCTout_
<div align="right">
<img src="https://github.com/FireGh0st/TargetDarts/assets/65304881/7b5ed609-b488-48d2-921c-b24763865b45" width="80dpi"> 
</div>
