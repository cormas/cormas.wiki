###### tags: `CORMAS` `GlamourToolkit`

# Reflexion Proto Cormas : Zone 51

## Idée de départ : 
Comment mettre en Scènes la construction d'un modèle et son exploration.

### Constats
Il y a un véritable enjeu pour CORMAS de penser d'une manière décloisonner les approches de modélisation. Deux constats après MISS-ABMS 2019: 
* pour la première fois, moins d'étudiants ont choisi CORMAS que Gama ou Netlogo
* Ces étudiants sont liés à des projets du CIRAD et ils s'imaginent à raison qu'ils pourront avoir de l'aide sur leurs projets.

Donc il faut arriver à redevenir séduisant pour des étudiants/débutants en modélisation à base d'agents.

Un "*low-hanging fruit* " me semble être dans une manière de repenser l'interaction avec le modèle complètement lié à Pharo : de la création de modèles à l'exploration. Pour cela il semble que [GT](https://gtoolkit.com/) soit un outil particulièrement adapté.

### Objectif
Construire une *story* de modélisation qui facilite la création d'un modèle à base d'agents aux utilisateurs finaux au travers de GT. Pour le moment, l'utilisateur final est un modélisateur qui n'a que très peu de culture informatique (psyché relativement neuve, mais qui ne comprend pas forcément les variables de classe et les variables d'instance).

## Implémentation
### Modélisation (dev du modèle)
On veut donc mettre en place un exemple de base dans lequel on lance un "*playground*" CORMAS vide.

![](https://)![](https://hackmd.iscpif.fr/uploads/upload_4c4bd392bd7a0c3fca05b26978e792b0.png)
Fig : 1 Playground Cormas

Il faudrait peut-être que le menu ne se contente pas de ces 3 classes (Social, spatial, passive)...

Dans la colonne de droite, quand une classe d'agent est sélectionnée, on a accès à ses méthodes, et on peut en créer. On peut aussi créer (je ne sais pas comment) ses variables. Il faut juste cacher les aspects variable d'instance et variable de classe.

![](https://hackmd.iscpif.fr/uploads/upload_118a687f2fd05663be30c77b07446fa0.png)
fig 2 : Par exemple la classe `mushroomHunter` a plusieurs classes

### Exploration 
