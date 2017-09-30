Easy fix to allow SARA to connect to internet through wifi and use his ethernet network at the same time :+1:  
`route del default gw eth.router.ip.address`  
`route del default gw 192.168.1.254`  

> #### SARA laptop IP : 192.168.1.250  
> #### SARA-UI IP : 192.168.1.200  
> #### SARA Routeur IP : 192.168.1.254  

## Remote computer

### ~/.bashrc file 
`export ROS_MASTER_URI=http://192.168.1.250:11311`  

### /etc/hosts file 
`192.168.1.250	wm-sara`   


***
## SARA computer

### ~/.bashrc file 
`export ROS_MASTER_URI=http://127.0.0.1:11311`  

### /etc/hosts file 
`127.0.0.1	localhost wonderland`  
`127.0.1.1	wm-sara`  
`192.168.1.200	sara-ui`  
`remote-ip      computer-name`  

***
## UI raspberry pi

### ~/.bashrc file 
`export ROS_MASTER_URI=http://192.168.1.250:11311`  

### ~/.zshrc file 
`export ROS_IP=192.168.1.200`  
`export ROS_MASTER_URI=http://wm-sara:11311/`  

### /etc/hosts file 
`127.0.0.1	localhost`  
`127.0.1.1	sara-ui`  
`192.168.1.250	wm-sara`