#
### AMBER also offers to access the Master remotely, like Ipad or laptop with cable or WIFI in the same LAN network. 
#

![Gripper](https://github.com/AmberInside/Amber_AI_ROS2/blob/main/Docs/AMB_controller/imgs/Information-s.png)

1.  Download the link below to replace the file of b1.sh in /home/amber

https://github.com/AmberInside/Amber_AI_ROS2/blob/main/Docs/b1.sh

2. Connect the Master to a router (DHCP enabled) by a regular Ethernet cable to get IP![](https://github.com/AmberInside/Amber_AI_ROS2/blob/main/Docs/AMB_controller/imgs/1.png). 

For expample, as shown above, the IP of the Master obtained from the router is 192.168.1.9, select this option and submit by the button, "Configuration".

Step 3, After then, power on the Master, X-hub and B1 Arm, run the start command as before. you're able to control B1 Arm by any devices in the same LAN network by http://192.168.1.9:85/. 

> Remember, if the IP in your LAN is x.x.x.x, the access url should be http://x.x.x.x:85/. 
 
>If WLAN or LAN's firewall is enabled, please add tcp port 80, 8080![](https://github.com/AmberInside/Amber_AI_ROS2/blob/main/Docs/AMB_controller/imgs/2.png) and UDP port 25001![](https://github.com/AmberInside/Amber_AI_ROS2/blob/main/Docs/AMB_controller/imgs/3.png) to the inbound rules.
