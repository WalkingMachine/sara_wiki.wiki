# List des logiciels et applications à installer pour la compétition:

## ROS et dependances

Utilisez le [Script de deployement](https://github.com/lucasmaurice/settings/blob/master/deploy-ros.sh) à cloner et executer.

```
wget https://raw.githubusercontent.com/lucasmaurice/settings/master/deploy-ros.sh 
./deploy-ros.sh
rm deploy-ros.sh
```

## Flexbe

Pour pouvoir éditer et tester les states machines.

Suivre les explications données ici (Surtout la partie FLEXBE): [Sara Behaviors](https://github.com/WalkingMachine/sara_behaviors/blob/master/README.md)

## BBoxLabelTool et ffmpeg

Affin de preparer le dataset d'images pour le training de Yolo. 

```
sudo apt install ffmpeg
```

Voir le tutoriel du [wiki](https://github.com/WalkingMachine/sara_wiki/wiki/), partie [steps](https://github.com/WalkingMachine/sara_wiki/wiki/Create-a-custom-dataset-(YOLO)#steps).