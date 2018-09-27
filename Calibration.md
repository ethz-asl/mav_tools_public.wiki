# Timing Calibration
Presented first because it is often overlooked and always important. As a rule of thumb if your timestamping is off, any motion based calibration or multi-sensor fusion will give terrible results. It is also very hard to fix in software or with post processing.

To see some of the reasons why time calibration is improtant / difficult see [this paper](http://www.gilitschenski.org/igor/publications/201709-iros-temporal_calibration/iros17-temporal_calibration.pdf) or the [VI sensor](https://github.com/ethz-asl/mav_tools_public/wiki/Visual-Inertial-Sensors) part of the Wiki. The TLDR is that poor sensor timesync is a very common problem with most drivers just giving arrival times.

When nothing but arrival times are available there will always be an unknown time offset, but we can improve the frame to frame jitter. To do this we use the [Cuckoo Time Translator Library](https://github.com/ethz-asl/cuckoo_time_translator)

# Quick overview

| Sensor A | Sensor B | Method | Comments
|:-----------:|:-----------:| :-------:|:-------:|
| Camera | Camera | [Kalibr](https://github.com/ethz-asl/kalibr)  | Easy and very accurate.
| Camera | Camera (no overlap in FOV) | [Hand-eye-calibration](https://github.com/ethz-asl/hand_eye_calibration) | Calibrating both to a common IMU is preferred.
| Camera | Thermal Camera | [Kalibr](https://github.com/ethz-asl/kalibr)  | Use a checkerboard that has mirrors instead of white squares.
| Camera | IMU | [Kalibr](https://github.com/ethz-asl/kalibr) | Activate timing calibration flag |
| Camera (No calibration target) | IMU | [Maplab](https://github.com/ethz-asl/maplab) | A full VI SLAM pipeline that also does calibration parameters |
| Pose sensor | Camera | [Hand-eye-calibration](https://github.com/ethz-asl/hand_eye_calibration) | A large range of rotations is needed for accurate results
| Pose sensor | Pose Sensor | [Hand-eye-calibration](https://github.com/ethz-asl/hand_eye_calibration) | Uses the same pipeline as above, without image based target extraction
| Pose sensor | 3D Lidar | [Lidar Align](https://github.com/ethz-asl/lidar_align) | Fairly new and only tested on a few setups
| Position sensor | Anything | ? | Let us know if you have a good solution

### Other tools

* **[MAV Trajectory Tools](https://github.com/ethz-asl/matlab_trajectory_tools):** finds the transformation aligning a pair of pose and/or position sensors. Good for finding RMS errors in an estimator or comparing to GPS.
* **[Multi-sensor Fusion](https://github.com/ethz-asl/ethzasl_msf):** an EKF library that supports the online calibration of a wide range of different sensors with known timing offsets.
* **[Time Autosync](https://github.com/ethz-asl/time_autosync):** a basic tool that tries to find the timing offset between a camera / depth sensor and an IMU online. Too CPU heavy for continually use, but can be a useful debugging tool.
* **[OOMACT](https://github.com/ethz-asl/oomact):** a large multi-purpose extrinsic calibration toolbox that attempts to abstract sensors types and automatically perform tasks such as Jacobin computation. An excellent backend, used by the above hand-eye calibration.