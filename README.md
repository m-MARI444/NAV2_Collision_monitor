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

## Mark poles and walls in RViz

With the map server running and both packages built and sourced, open the editor.

```bash
rviz2 -d "$(ros2 pkg prefix --share nav2_rviz_plugins)/rviz/static_features.rviz"
```

![The Static Features panel with three orange poles and a cyan wall](nav2_collision_monitor/doc/static_feature_editor.png)

Choose **Pole**, enter a radius in metres and click each centre. Choose **Wall** and
click both endpoints. Double-click a row to enter precise measurements. Save the
survey as `static_features.yaml`. The original occupancy map stays unchanged.

Set `scan.static_features.file` to the saved file's absolute path and remove any
inline poles and segments for that scan source. The monitor reads the file on
configuration. See the [setup and parameter examples](nav2_collision_monitor/README.md#mark-features-in-rviz).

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

The two packages here are based on
[Navigation2 at 098196f](https://github.com/ros-navigation/navigation2/tree/098196f87958a6d36c872347c106d870bc5114d1).
Use matching Nav2 dependencies. In a Nav2 source workspace, replace the
`nav2_collision_monitor` and `nav2_rviz_plugins` directories with these copies
so colcon discovers only one of each. From the workspace root, run

```bash
colcon build --packages-up-to nav2_collision_monitor nav2_rviz_plugins nav2_lifecycle_manager
source install/setup.bash
```

- [Package tests](nav2_collision_monitor/test/poles/README.md#package-tests) cover tracking, transforms, polygon selection and node behavior.
- [Headless Gazebo scenarios](nav2_collision_monitor/test/poles/README.md#reproduce-the-simulation) exercise seven cases over 1,981 scans.
- [Lifecycle replay](nav2_collision_monitor/test/poles/README.md#lifecycle-replay) compares 1,253 commands from the installed node with the simulation and checks both restart paths.

These results come from simulation. Hardware testing is still pending. A return
within the map tolerance can be indistinguishable from the surveyed surface.
Keep an unfiltered stop zone and validate clearance on the target platform.
