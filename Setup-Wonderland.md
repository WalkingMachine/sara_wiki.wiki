### Initialize database
The database should be initialized and running on the main server.  
http://wonderland:8000/admin/

### Run the database and the map  
On the server launch :
* python ~/sara_ws/src/wonderland/manage.py runserver ip_address:8000  
* roscore  
* rosrun map_server map_server ~/sara_ws/src/sara_navigation/maps/map_name.yaml  
* rosrun wonderland publish_objects_3D.py  
* rviz

### Add objects
Connect to http://wonderland:8000/admin/ with the given credentials.  
  
To add objects click on add besides entity :    
![](http://i.imgur.com/goF0r2E.png)  
Fill the needed informations :  
* EntityClass = obejct name seen by wonderland  
* EntityName = object  
* EntityCategory = the category given by the robocup  


![](http://imgur.com/BtvwmLQl.png)
### Set position


### 