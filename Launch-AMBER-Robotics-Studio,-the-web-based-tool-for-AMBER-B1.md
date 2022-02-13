AMBER B1 RObotic Studio is a cross-platform web-based tool that provides Controlling, Dragging to program, monitoring, and testing functions for AMBER Multi-Axis robots and gripper.

# Getting Start 
**Important: ** EVERY time to launch AMBER B1,  please follow the steps below exactly.

### Step 1, Make sure B1 is POWERED ON with ZERO POSITION.

About Zero Position, see https://raw.githubusercontent.com/AmberInside/Amber_AI_ROS2/main/Docs/initial_position.png

### Step 2, Power on the Master box,  **keep the e-stop in RELEASE mode**. open a terminal and run /home/amber/ros2_ws/start.sh

### Step 3, Run /home/amber/b1.sh

### Step 4, open firefox and visit http://127.0.0.1:85/

![Main page](https://github.com/AmberInside/Amber_AI_ROS2/blob/main/Docs/AMB_controller/imgs/main-s.png)

* ![](https://github.com/AmberInside/Amber_AI_ROS2/blob/main/Docs/AMB_controller/imgs/1.png) The connection status between B1 and Master System. If it shows disconnected, pls click the button to connect them.
* ![](https://github.com/AmberInside/Amber_AI_ROS2/blob/main/Docs/AMB_controller/imgs/2.png) The power status of B1, click the power button to power the B1 on EVERY TIME.
* ![](https://github.com/AmberInside/Amber_AI_ROS2/blob/main/Docs/AMB_controller/imgs/3.png)![](https://github.com/AmberInside/Amber_AI_ROS2/blob/main/Docs/AMB_controller/imgs/4.png) This area shows the Joint (or Actuator) degree from the 0 position. Click button,+, the joint will make a clockwise turn (it's 3 degrees by default), the button,-, make a turn on the oppsite side. 
 
* ![](https://github.com/AmberInside/Amber_AI_ROS2/blob/main/Docs/AMB_controller/imgs/5.png) Section TCP(Tool Center Position), the status will follow the step with the Joint Space changing.
--Important: If you click the button in the section TCP, please click the Z axis first to keep the B1 to an available attidude, the other axis's button, X/Y/Roll/Pitch/Yaw, will works.
* ![](https://github.com/AmberInside/Amber_AI_ROS2/blob/main/Docs/AMB_controller/imgs/6.png) It shows B1's Arm Angel status. 

* ![](https://github.com/AmberInside/Amber_AI_ROS2/blob/main/Docs/AMB_controller/imgs/9.png) When you change this number, the B1 will change the speed to make turns. The number means how many second when you click + or - once in Joint Space.
* ![](https://github.com/AmberInside/Amber_AI_ROS2/blob/main/Docs/AMB_controller/imgs/8.png) The B1 will go back to the zero position once you click the home button.