# Mapping Arena

To map the arena, you need to run the following node:

1. ```roslaunch sara_launch wm_gmapping.launch```
2. ```roslaunch sara_teleop sara_teleop.launch```
3. ```rviz```

Then drive the robot in the arena slowly and make sure there is no one around.

When done run the following command:

```rosrun map_server map_saver [-f mapname]```
