# Nav2 Collision Monitor — mapped poles

A robot passing a surveyed pole can slow down while the pole is inside its stop
polygon. If another object steps into the same polygon, its lidar returns still
count toward a stop.

[![RViz replay of the robot passing a pole, stopping for a crossing object, and stopping close to the pole](nav2_collision_monitor/doc/mapped_poles.gif)](nav2_collision_monitor/doc/mapped_poles.mp4)

[Watch the MP4](nav2_collision_monitor/doc/mapped_poles.mp4) ·
[View the example YAML](nav2_collision_monitor/test/poles/pole_monitor.yaml) ·
[Run the simulation](nav2_collision_monitor/test/poles/README.md)

## What the replay shows

| Run | Result |
| --- | --- |
| Pass a mapped pole | The command falls from 0.50 to 0.12 m/s and recovers after the pass. |
| Cross beside the pole | 19 returns from the crossing object trigger a stop. The 33 confirmed pole returns remain outside the 0.55 m limit. |
| Drive 0.20 m closer | Seven pole returns enter the 0.55 m limit and trigger a stop. |

The speed shown in RViz is the commanded speed. The dashed circle marks the
inner distance measured from the robot's base frame.

## Design

![Scan processing and velocity selection in Collision Monitor](nav2_collision_monitor/doc/mapped_features.svg)

The scan source transforms each return into a fixed frame at the scan timestamp.
It compares the return with a surveyed pole or line segment. The example starts
tracking a pole at least 3 m away and requires 2 s of observations over at least
10 distinct scans. Deactivating the node clears that history.

The active velocity polygon sets the distance limits. The nearest confirmed
return inside the polygon controls the speed reduction. Unmatched returns and
confirmed returns inside the inner limit count toward the normal stop threshold.

[Read the configuration guide](nav2_collision_monitor/README.md#configure-the-scan-source-and-stop-polygon)
for the distance, confidence and acceleration settings. Tracking is off by default.

## Build and test

This repository contains the `nav2_collision_monitor` package from
[Navigation2 at 098196f](https://github.com/ros-navigation/navigation2/tree/098196f87958a6d36c872347c106d870bc5114d1)
with [the mapped feature changes](https://github.com/m-MARI444/NAV2_Collision_monitor/commit/14892180b241711c53b39215daa81fe35381e7ab).
Use the matching Nav2 dependencies in your ROS 2 workspace. If building Nav2 from
source, replace its `nav2_collision_monitor` directory with the one here so colcon
finds only one copy.

- [Package tests](nav2_collision_monitor/test/poles/README.md#package-tests) cover tracking, transforms, polygon selection and node behavior.
- [Headless Gazebo scenarios](nav2_collision_monitor/test/poles/README.md#reproduce-the-simulation) exercise seven cases over 1,981 scans.
- [Lifecycle replay](nav2_collision_monitor/test/poles/README.md#lifecycle-replay) compares 1,253 commands from the installed node with the simulation and checks both restart paths.

These results come from simulation. Hardware testing is still pending. A return
within the map tolerance can be indistinguishable from the surveyed surface.
Keep an unfiltered stop zone and validate clearance on the target platform.
