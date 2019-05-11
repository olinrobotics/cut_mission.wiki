# Information
This node subscribes to '/waypoints' and publishes twist messages to '/state_controller/cmd_behavior_twist'. It directs the tractor from the first waypoint to the other, without doing anything else along the way.
# How to Use
Run without visualization
```
rosrun cut_mission P2PBehavior
```
Run with visualization
```
rosrun cut_mission P2PBehavior _visualization:=True
```
If you want to manually publish waypoints, enter the following, filling in the waypoints with what you want.
```
rostopic pub /waypoints cut_mission/WaypointPairLabeled "label: 'p2p'
waypoint1:
  index: 0
  point: {x: 0.0, y: 0.0, z: 0.0}
  behavior: {data: ''}
  forward: {data: false}
  autocontinue: {data: false}
waypoint2:
  index: 0
  point: {x: 0.0, y: 0.0, z: 0.0}
  behavior: {data: ''}
  forward: {data: false}
  autocontinue: {data: false}"
```
Alternatively, once you get to type /waypoints, you can hit tab twice to have the terminal autofill the information. Just make sure the label has p2p in it.