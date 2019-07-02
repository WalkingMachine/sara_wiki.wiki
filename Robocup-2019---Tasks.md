## Tasks
* Réception robot
* Charger batteries
* Vérifications électriques robot (APA)
    * Sorties DC-DC
    * Vérification Fuses
    * Vérification connecteurs, fils lousses
* Tests Robot (Raph, Véro, Huynh-Anh)    
    * Bras
    * Tête
    * Caméra
    * Lidar
    * Navigation
    * Colonne
* Setup Réseau (APA)
* Mapping (Philippe)
* Achat Dataset d'objets (Alex, Olivier, Nick)
* Learning objets (Jeff)
* Setup Wonderland (Quentin)

***
## Notes
* ssh jeffrey@66.131.157.222

## wm_dataset_preparation
* roslaunch openni2_launch openni2.launch
* rosrun topic_tools throttle messages /camera/rgb/image_raw 2.0 /camera/rgb/image_raw/slow
* rosrun wm_dataset_preparation extract_object.py
* rqt

## darknet
* darknet/cfg/yolo-robocup2019.cfg
    * filter = (COUNT+5)*5
    * classes = COUNT
* darknet/cfg/robocup2019.data
* darknet/data/robocup2019.names
* darknet/train_robocup2019.txt
    * data/NAME/filename.JPEG
* darknet/test_robocup2019.txt
    * data/NAME/filename.JPEG
***
## objets
* Tableware
    * Bowl (I)
    * Spoon
    * Fork
* Candies
    * Biscuit       [B]
    * Frosty fruits [B](I)
    * Snakes        [B](I)
* Cleaning Stuff
    * Cloth
    * Dishwasher tab
    * Sponge (I)
    * Trash bags
* Drinks
    * Beer [B]
    * Chocolate Milk (I)
    * Coke (I)
    * Juice [B] (I)
    * Lemonade (I)
    * Tea bag (I)
    * Water [B]
* Food
    * Carrot [B] (I)
    * Cereals [B]
    * Noodles [B]
    * Onion [B]
    * Vegemite [B](I)
* Fruits 
    * Apple [B]
    * Kiwi [B]
    * Lemon [B](I)
    * Orange [B]
    * Pear [B](I)
* Snacks 
    * Cheetos [B]
    * Doritos [B]
    * Shapes chicken
    * Shapes pizza
    * Twisties [B]