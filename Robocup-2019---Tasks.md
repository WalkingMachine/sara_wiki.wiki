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

* Candies
    * 1.Biscuit       [B] (I)
    * 2.Frosty fruits [B] (I)
    * 3.Snakes        [B] (I)
* Cleaning Stuff
    * 4.Cloth (I)
    * 5.Dishwasher tab (I)
    * 6.Sponge (I)
    * 7.Trash bags (I)
* Drinks
    * 8.Beer [B]
    * 9.Chocolate Milk (I)
    * 10.Coke (I)
    * 11.Juice [B] (I)
    * 12.Lemonade (I)
    * 13.Tea bag (I)
    * 14.Water [B]
* Food
    * 15.Carrot [B] (I)
    * 16.Cereals [B] (I)
    * 17.Noodles [B] (I)
    * 18.Onion [B] (I)
    * 19.Vegemite [B] (I)
* Fruits 
    * 20.Apple [B] (I)
    * 21.Kiwi [B] (I)
    * 22.Lemon [B] (I)
    * 23.Orange [B] (I)
    * 24.Pear [B] (I)
* Snacks 
    * 25.Cheetos [B] (I)
    * 26.Doritos [B] (I)
    * 27.Shapes chicken (I)
    * 28.Shapes pizza (I)
    * 29.Twisties [B] (I)
* Tableware
    * 30.Bowl (I)
    * 31.Shot glass (I)
    * Spoon
    * Fork