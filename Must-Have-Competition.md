# List des logiciels et applications à installer pour la compétition:

## ROS et dependances

Utilisez le [Script de déploiement](https://github.com/lucasmaurice/settings/blob/master/deploy-ros.sh) à cloner et exécuter.

Il va cloner les packages principaux de S.A.R.A. ([sara_msgs](https://github.com/WalkingMachine/sara_msgs), [sara_launch](https://github.com/WalkingMachine/sara_msgs) et [sara_behaviors](https://github.com/WalkingMachine/sara_behaviors)) et les packages nécessaires pour préparer la compétition ([BBoxLabelTool](https://github.com/WalkingMachine/wm_object_detection) et [wonderland](https://github.com/WalkingMachine/wonderland))

```
wget https://raw.githubusercontent.com/lucasmaurice/settings/master/deploy-ros.sh 
chmod +x deploy-ros.sh
./deploy-ros.sh
rm deploy-ros.sh
```

## Flexbe

> Le dépôt est maintenant .

Pour pouvoir éditer et tester les states machines.

Le dépôt sera déjà cloné. Il faut juste suivre les explications données dans [le README.md de Sara Behaviors](https://github.com/WalkingMachine/sara_behaviors/blob/master/README.md) (Surtout la partie **FLEXBE**)

## BBoxLabelTool et ffmpeg

> Les dépendances et dépôt sont maintenant installées par le script. Il faut juste préparer le data-set en suivant le [tutoriel](https://github.com/WalkingMachine/sara_wiki/wiki/Create-a-custom-dataset-(YOLO)) du [wiki](https://github.com/WalkingMachine/sara_wiki/wiki/), partie [steps](https://github.com/WalkingMachine/sara_wiki/wiki/Create-a-custom-dataset-(YOLO)#steps).

Affin de préparer le data-set d'images pour le training de YOLO. 