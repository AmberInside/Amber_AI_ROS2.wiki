- [Units:](#units)
- [**一、 Initialize Robot**](#一-initialize-robot)
  - [**1.Power ON/OFF**](#1power-onoff)
  - [**2. Listening mode**](#2-listening-mode)
  - [**3. Joint Calibration**](#3-joint-calibration)
- [**二、Joint control**](#二joint-control)
  - [**1.Get Joint status**](#1get-joint-status)
  - [**2. Single Joint move once**](#2-single-joint-move-once)
  - [**3. Multi-Joint move**](#3-multi-joint-move)
  - [**4. Cartesian control**](#4-cartesian-control)
- [**三、Dragging to Teach**](#三dragging-to-teach)
  - [**1. Enable/Dragging to Teach**](#1-enabledragging-to-teach)
  - [**2. Disable Dragging to teach**](#2-disable-dragging-to-teach)
  - [**3. Replaying**](#3-replaying)
  - [**4. Stop replaying（Disable replaying mode）**](#4-stop-replayingdisable-replaying-mode)
- [**四、I\/O Tools**](#四io-tools)
  - [**1. Gripper Control**](#1-gripper-control)

## Units:
Speed: Arc/Second;

Position: Arc;

Time: Second;

Current: A;

Voltage: V;


## **一、 Initialize Robot**
 ### **1.Power ON/OFF**

*When it's powered on, B1 is set to position control mode by default.

  **Request:：**
> - Length 10 Bytes，Data isLittle End。
> - 0~1 Bytes, the command Number（uint16\_t） is 1。
> - 2~3 Bytes, the command Length（uint16\_t），is 12。
> - 4~7 Bytes, the Joint ID(uint32\_t)，will be attached by the of Return data。
> - 8~9 Bytes(uint16\_t）,0 means Power OFF，1 means Power ON。


|**Request Bytes**|0|1|2|3|4|5|6|7|8|9|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**|Command Number is 10|Length is 10|Joint ID|0 是Power OFF，1 是Power ON|
|**Data type**|uint16\_t|uint16\_t|uint32\_t|uint16\_t|


 **Return：**
> - Length is 9 Bytes
> - The 9th Byte means success or failure
> - 0：failure ， 1：success



|**Return Bytes**|0|1|2|3|4|5|6|7|8|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**|Command Number, 10|Length, 9|Joint ID list|0：failure 1：success|
|**Data type**|uint8\_t|
* Joint ID list, connected by ",", e.g. 0,1,2,3,4,5,6,7; The following is the same.
* Joint ID, 7, only userd for Gripper.

 ### **2. Listening mode**

The command to check the listening mode status (Ready to work)

 **Request:：**
> - Length 8 Bytes，Data isLittle End。
> - 0~1 Bytes is filled with command Number（uint16\_t）, 1。
> - 2~3 Bytes is filled with the command Length（uint16\_t），8。
> - 4~7 Bytes is Joints ID(uint32\_t)，will be attached by the end of Return Data。


|**Request Bytes**|0|1|2|3|4|5|6|7|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**|Command Number, 11|Length, 8|Joint ID list|
|**Data type**|uint16\_t|uint16\_t|uint32\_t|

 **Return：**
> - Length: 15 Bytes
> - The first 8 Bytes represents up to 8 Joints ID (Range:0\~7)


|**The first 8 Bytes**|0|1|2|3|4|5|6|7|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**|Command Number, 11|Length, 15|Joint ID List|
|**Data type**|uint16\_t|uint16\_t|uint32\_t|

> - The last 7 Bytes：|1~7 means Joint status| ，the value shouldn't be 0. If any of them is 0, means the robot is not ready yet.
> - Joint ID is 0~7，Data type is uint8
**Joint ID of 7, represent I\/O Tools, Gripper.

|**Last 7 Bytes**|8|9|10|11|12|13|14|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**|Joint 1~7 status|
|**Data type**|uint8\_t|


 ### **3. Joint Calibration**

 **Request:：**

> - Length: 12 Bytes，Little End。
> - 0~1 Bytes: Command Number（uint16\_t） is 1。
> - 2~3 Bytes: Command Length(=（uint16\_t），is 8。
> - 4~7 Bytes: Joints ID Calibrated(uint32\_t)，will be attached in the Return Data。
> - 8\~11 Bytes: （uint32\_t）the specific joint ID to calibrate（1\~8）。



|**Request Bytes**|0|1|2|3|4|5|6|7|8|9|10|11|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :- | :-: |
|**Data**|Command Number, 7|Length, 12|Joint ID return|Joint ID（1~8）|
|**Data type**|uint16\_t|uint16\_t|uint32\_t|uint32\_t|


 **Return：**
> - Length is 9 Bytes。
> - the 9th Byte is the result of calibration。
> - 0 means failed、1 means success。

|**返回Bytes**|0|1|2|3|4|5|6|7|8|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**|Command Number,7|Length, 9|Joint ID list |0：success 1：failed|
|**Data type**|uint8\_t|

## **二、Joint control**
 ### **1.Get Joint status**

 **Request:：**

> - Length is 8 Bytes，Data is Little End。
> - 0~1 Bytes, Command Number（uint16\_t） is 1。
> - 2~3 Bytes, Command Length（uint16\_t） is 8。
> - 4~7 Bytes, Joint ID(uint32\_t)，attached by the end of Return Data。

|**Request Bytes**|0|1|2|3|4|5|6|7|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**|Command Number, 1|Length, 8|Joint ID list|
|**Data type**|uint16\_t|uint16\_t|uint32\_t|

**Return：**
> - Length is 120 Bytes。
> - The first 8 Bytes：ID is the specific Joint ID list that's requested（Range 0~7，7 means Gripper）。


|**The first 8 Bytes**|0|1|2|3|4|5|6|7|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**|Command Number, 1|Length,120|Joint ID list|
|**Data type**|uint8\_t|

> - The last 112 Bytes are |Joint ID 1\~8 position|Joint ID 1\~8 speed| X-Y-Z |Roll-Pitch-Yaw|XYZ speed|R-P-Y angular speed|Arm Angle|
> - All data type is float。

|**Last 112 Bytes**|Joint 1\~8 position|1\~8 speed|X-Y-Z|Roll-Pitch-Yaw|XYZ speed|R-P-Y speed|Arm Angle|
| :- | :- | :- | :- | :- | :- | :- | :-: |
|**Data type**|float|float|float|float|float|float|float|

 ### **2. Single Joint move once**

Attention: Even if moving a specific joint, the other joints target position is filled with the last position. 
> - ### **Request:：**
> - Length: 44 Bytes, Little End。
> - The first 8 Bytes: Command Number、Length 、Joint ID。
> - Last 36 Bytes： |Joint ID 1~8 target postion|time to target(second)|

|**Request Bytes**|0|1|2|3|4|5|6|7|8～43|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**|Command Number, 4|Length, 44|Joint ID list||Joint ID 1~8 target position|time||
|**Data type**|uint16\_t|uint16\_t|uint32\_t|uint32\_t|


 **Return：**

> - Length: 9 Bytes。
> - The 9th Byte return 0：failure, 1：success。


|**Return**|0|1|2|3|4|5|6|7|8|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**|Command Number, 4| Length is 9 | Joint ID | 0：failure 1：success |
|**Data type**|uint8\_t|

### **3. Multi-Joint move**

**Request Data**

> - Length, 12+36\*N Bytes（Less than 500K）。
> - The first 12 Bytes means,

|**The first 12 Bytes**|0|1|2|3|4|5|6|7|8|9|10|11|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :- | :-: |
|**Data**| Command Number, 5 | Length, 12+36\*N | Joint ID list | N （uint32\_t）|
|**Data type**|uint16\_t|uint16\_t|uint32\_t|uint32\_t|

> - Every 36 Bytes are |Joint 1~8 position| Time to target|
> - Time is the duration from the beginning。
> - If the data cann't be sent in once command, the time has to be recalculated from 0 in next request。

|**Last 36 Bytes**|12～35|
| :-: | :-: |
|**Data**||Joint ID 1~8 target postion|Time to target||
|**Data type**|uint32\_t|


 **Return：**

> - Length is 9 Bytes。
> - The 9th Byte return 0：failure, 1：success。


|**Return Bytes**|0|1|2|3|4|5|6|7|8|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**| Command Number, 5 | Length, 9 | Joint ID | 0：failure 1：success |
|**Data type**|uint8\_t|

### **4. Cartesian control**

 **Request:：**
> - Length: 36 Bytes，Little End。

|**Request Bytes**|0|1|2|3|4|5|6|7|8～35|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**| Command Number, 6 | Length, 36 | Joint ID || X-Y-Z | R-P-Y | Time to target ||
|**Data type**|uint16\_t|uint16\_t|uint32\_t|uint32\_t|

 **Return：**

> > - Length is 9 bytes。
> > - The 9th Byte returns 0：failure, 1：success, 2：ik error。

|**Return Bytes**|0|1|2|3|4|5|6|7|8|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**|Command Number, 6|Length, 9|Joint ID|Excution result |
|**Data type**|uint8\_t|

## **三、Dragging to Teach**
### **1. Enable/Dragging to Teach**

**Request:：**

> - Length 8 Bytes，Data isLittle End。
> - 0~1 Bytes means Command Number（uint16\_t）, 1。
> - 2~3 Bytesis means Command Length（uint16\_t）, 8。
> - 4~7 Bytes means Joint ID list (uint32\_t)，attached by the end of Return Data。


|**Request Bytes**|0|1|2|3|4|5|6|7|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**|Command Number, 2|Length, 8|Joint ID list|
|**Data type**|uint16\_t|uint16\_t|uint32\_t|


 **Return：**
> - Length is 9 Bytes。
> - The 9 Bytes return 0：failure, 1：success, 2：It's Teaching 。


|**Return Bytes**|0|1|2|3|4|5|6|7|8|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**|Command Number, 2|Length, 9|Joint ID list | excution result|
|**Data type**|uint8\_t|

### **2. Disable Dragging to teach**

 **Request:：**

> - Length 8 Bytes，Data isLittle End。
> - 0~1 Bytes means Command Number（uint16\_t）, 1。
> - 2~3 Bytes means Command Length（uint16\_t），8。
> - 4~7 Bytes means Joint ID list (uint32\_t)，attached by the end of Return Data。


|**Request Bytes**|0|1|2|3|4|5|6|7|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**|Command Number, 3|Length, 8|Joint ID list|
|**Data type**|uint16\_t|uint16\_t|uint32\_t|


**Return：**
> - Length is 9 Bytes。
> - The 9 Bytes return 0：failure, 1：success, 2：It's Teaching.


|**Return Bytes**|0|1|2|3|4|5|6|7|8|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**|Command Number, 3|Length, 9|Joint ID| Excution Result|
|**Data type**|uint8\_t|

### **3. Replaying**

**Refer to: [**3. Multi-Joint move**](#3-multi-joint-move)


### **4. Stop replaying（Disable replaying mode）**

**Request:：**

> - Length: 8 Bytes，Little End。
> - 0~1 Bytes: Command Number（uint16\_t）, 1。
> - 2~3 Bytes: Command Length（uint16\_t）, 8。
> - 4~7 Bytes means Joint ID list (uint32\_t)，attached by the end of Return Data。


|**Request Bytes**|0|1|2|3|4|5|6|7|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**|Command Number, 8|Length, 8|Joint ID List|
|**Data type**|uint16\_t|uint16\_t|uint32\_t|


 **Return：**
> - Length: 9 Bytes
> - The 9 Bytes return 0：failure, 1：success.


|**Return Bytes**|0|1|2|3|4|5|6|7|8|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**|Command Number,  8|Length, 9|Joint ID| Excution Result|
|**Data type**|uint8\_t|

## **四、I\/O Tools**
### **1. Gripper Control**

 **Request:：**
> - Length: 12 Bytes，Little End
> - 0~1 Bytes, Command Number（uint16\_t）, 1
> - 2~3 Bytes: Command Length（uint16\_t）， 8
> - 4~7 Bytes: Joint ID (uint32\_t) attached by the end of Return Data.
> - 8~9 Bytes（uint16\_t）,0 means to Release，1 means to Hold.
> - 10\~11 Bytes（uint16\_t）, the Intensity of holding(range: 1\~300)；default 10.


|**Request Bytes**|0|1|2|3|4|5|6|7|8|9|10|11|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :- |
|**Data**|Command Number, 9|Length, 12|Joint ID|0: Release，1: Holding| Intensity |
|**Data type**|uint16\_t|uint16\_t|uint32\_t|uint16\_t|uint16\_t|


 **Return：**
> - Length: 9 Bytes
> - The 9th Bytes means the excution result
> - 0：failure, 1：success


|**Return Bytes**|0|1|2|3|4|5|6|7|8|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**Data**|Command Number, 9|Length,  9|Joint ID| Excution Result|
|**Data type**|uint8\_t|

