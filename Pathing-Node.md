# Pathing Node
This node supports two ROS services for dealing with waypoints. 
## It has two parts, both taking in waypoints. The get current twist part outputs a twist message that tells what direction the tractor should go to follow the line of the two waypoints. The second part, check arrival, outputs a boolean of whether the tractor has arrived at the destined waypoint.
To use the service, follow the directions below:
## Python
First you will need to import the services.
```python
from cut_mission.srv import *
```
### Check Arrival
The following will return the boolean response.arrived. Note: response.arrived is a ROS Bool, not a python bool.
```python
rospy.wait_for_service('checkArrival')
try:
    checkArrival = rospy.ServiceProxy('checkArrival', CheckArrival)
    response = checkArrival(self.wp_1, self.wp_2)
    return response.arrived
except rospy.ServiceException, e:
    print "Service call failed: %s"%e
```
### Get Current Twist
This will return the Twist message for the tractor.
```python
rospy.wait_for_service('getCurrentTwist')
try:
    getCurrentTwist = rospy.ServiceProxy('getCurrentTwist', GetCurrTwist)
    response = getCurrentTwist(self.wp_1, self.wp_2)
    msg.twist = response.vector
except rospy.ServiceException, e:
    print "Service call failed: %s"%e
```
## C++
In the header file you need to declare the service variables.
```c++
cut_mission::CheckArrival      arrive_srv;
cut_mission::GetCurrTwist      twist_srv;
```
First you will need to import the services, and initialize the services
```c++
#include <cut_mission/CheckArrival.h>
#include <cut_mission/GetCurrTwist.h>
```
In the initialization:
```c++
twist_client = n.serviceClient<cut_mission::GetCurrTwist>("getCurrentTwist")
arrive_client = n.serviceClient<cut_mission::CheckArrival>("checkArrival")
ros::service::waitForService("getCurrentTwist");
ros::service::waitForService("checkArrival");
```
### Check Arrival
The following will return the boolean response.arrived. Note: response.arrived is a ROS Bool, not a python bool.
```c++
arrive_srv.request.waypoint1 = waypoints->waypoint1;
arrive_srv.request.waypoint2 = waypoints->waypoint2;
arrive_client.call(arrive_srv);
return arrive_srv.arrived
```
### Get Current Twist
This will return the Twist message for the tractor.
```c++
twist_srv.request.waypoint1 = waypoints->waypoint1;
twist_srv.request.waypoint2 = waypoints->waypoint2;
twist_client.call(twist_srv);
return twist_srv.response.vector;
```