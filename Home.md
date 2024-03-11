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


## Objectif de développement
Lors de ce projet, notre professeur, [Damien Brun](https://www.damienb.run/), nous a demandé d'anticiper l'avancement de notre projet.
La coche indique si la date a été respecté.
### Version Alpha (11/03/2024)
Fonctionnement du système principal:
- [ ] Création de l’environnement
- [ ] Gestion de la cible 
- [ ] Lancement du projectile
- [ ] Physique du projectile

### Version Bêta (01/04/2024)
Mode de jeu:
- [ ] Score basique
- [ ] Vent
- [ ] Cible Mouvante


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


***


 _EpiCTout_
<div align="right">
<img src="https://github.com/FireGh0st/TargetDarts/assets/65304881/7b5ed609-b488-48d2-921c-b24763865b45" width="80dpi"> 
</div>
