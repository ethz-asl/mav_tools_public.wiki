# Prerequisites
To get up and running with our pipeline we assume you have:
* Hardware similar to that outlined in the [Basic MAV Hardware page](https://github.com/ethz-asl/mav_tools_public/wiki/Basic-MAV-Hardware)
* Excellent timesync (mentioned on every page on the wiki, because nothing works without it)
* Solid knowledge of C++, ROS, PX4, Sensor calibration, SLAM, MPC, and general MAV systems
* A few hundred hours for debugging, as nothing will be plug-and-play

# State-Estimation
Our recommenced solution is [Rovio](https://github.com/ethz-asl/rovio)

**Pros**
* Very lightweight leaving CPU for other tasks
* Robust to motion blur, dynamic scenes and poor illumination/texture
* Simple fusion of an additional pose sensor

**Cons**
* Very sensitive to poor timesync
* No loop-closure
* Can be difficult to tune

Other solutions:
* **[Rovioli](https://github.com/ethz-asl/maplab):** Rovio front-end with loop closure via Maplab, more CPU heavy but also provides some additional features such as automatic Rovio health monitoring.
* **[MSCKF-VIO](https://github.com/KumarRobotics/msckf_vio):** EKF approach that uses stereo data and a decoupled feature tracker
* **[VINS-Mono](https://github.com/HKUST-Aerial-Robotics/VINS-Mono):** Pose graph based visual inertial estimator, offers loop closure, timeoffset estimation and a few other nice features. Requires some movement to initialize and uses more CPU than the above approaches, but generally considered the most accurate of the listed VI approaches.
* **[ORB-SLAM2](https://github.com/raulmur/ORB_SLAM2):** Very accurate camera only pose graph approach. A bit of a CPU hog that gets lost when turning fast. Great for offline processing, but I don't ever want to fly with it in the loop.