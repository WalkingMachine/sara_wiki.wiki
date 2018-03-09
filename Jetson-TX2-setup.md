## Setup
* Connect an HDMI display
* Connect a keyboard and a mouse
* Connect the power supply and start by pressing the power button
* Connect to linux : nvidia/nvidia

## Installation
* Open terminal
* `sudo apt update`
* `sudo apt upgrade`
* On another computer, download [JetPack](https://developer.nvidia.com/embedded/jetpack)  
* Follow the [installation guide](http://docs.nvidia.com/jetpack-l4t/index.html#developertools/mobile/jetpack/l4t/3.2/jetpack_l4t_install.htm)
* On Jetson TX2 Install ROS  
  * `git clone https://github.com/jetsonhacks/installROSTX2.git`
  * `cd installROSTX2`
  * `./updateRepositories.sh`  
  * `./installROSTX2`  
  * `./setupCatkinWorkspace.sh sara_ws`  
