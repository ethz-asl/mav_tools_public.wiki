# Timing Calibration
Presented first because it is often overlooked and always important. As a rule of thumb if your timestamping is off, any motion based calibration or multi-sensor fusion will give terrible results. It is also very hard to fix in software or with post processing.

To see some of the reasons why time calibration is improtant / difficult see [this paper](http://www.gilitschenski.org/igor/publications/201709-iros-temporal_calibration/iros17-temporal_calibration.pdf) or the [VI sensor](https://github.com/ethz-asl/mav_tools_public/wiki/Visual-Inertial-Sensors) part of the Wiki. The TLDR is that poor sensor timesync is a very common problem with most drivers just giving arrival times.

When nothing but arrival times are available there will always be an unknown time offset, but we can improve the frame to frame jitter. To do this we use the [Cuckoo Time Translator Library](https://github.com/ethz-asl/cuckoo_time_translator)

# Multi-sensor calibration

All our calibration approaches assume:
* A rigid connection between the sensors
* The sensors provide timestamps that are accurate (though some tools allow a fixed offset between sensors)
* With the exception of biases all intrinsics are fixed (i.e. camera's have a fixed focal length)
* Cameras are global shutter (rolling may work, but we offer no guarantees) 

## Calibration procedure.
The easiest way to calibrate the sensors and build up a TF tree is to assign one sensor to be the origin and calibrate everything else relative to it. We have found that a system's IMU works well for this as we usually have some procedure for calibrating other modalities to it.

### Observability 
The most difficult part of calibrating can be ensuring all parameters are observable. For example in motion based calibration if the system moves along a flat plane it is impossible to tell how far apart two sensors are apart in the direction perpendicular to the plane. As a rule
* For camera lens calibration you want to sample the whole image space, and so ensure you have target observations from the corners and edges as well as the middle of the image.
* For hand-eye calibration you want to sample the whole rotation space and should try provide very large changes in roll, pitch and yaw.
* For IMU calibration you again need to sample the rotation space, but also wish the movement to be at a speed such that the signal to noise ratio of the gyro and accelerometer is high.
* For camera calibration that involves motion having blur free images helps a lot. Unlike the human eye cameras have a linear response to light and even on an overcast day, outdoors is orders of magnitude brighter than inside. Alternatively invest in some bright lights.

### Calibration Motions
While some work has been done towards finding optimal calibration motions, the findings are usually that random movement is near optimal. Most people working in the area have their own favorite calibration 'dance'. For example when I calibrate a handheld sensor I perform the following
* A few circles in the x-y, x-z and z-y plane, while rotating the sensor to continually point at the calibration targets center.
* in place roll, yaw and pitch such that the target moves to the edge of the FOV but does not leave it.
* random figure 8's while twisting the sensor.

### Data length
The more data you collect the more accurate the calibration will be. However, as a rule of thumb you hit diminishing returns quickly and only need 1 to 2 minutes of data.

### Big heavy systems
The above motion advice is great for a handheld sensor or 3 kg MAV, but what about a half tonne ground vehicle? Unfortunately there are no easy answers. If possible place your sensors on a detachable plate that can be removed and calibrated separately. Another option is to lift the system up with a crane and rock it around while it is hanging. If this isn't possible all you can really do is try drive on uneven terrain and get the system rolling and turning as much as possible. As a rule of thumb rotation estimation can work with worse data than translation estimation, so in the extreme case it may be best to calibrate rotation automatically and than just measure translation with a tape measure.

## Quick overview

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

# System Id

System id is basically just fancy calibration with actuators and most of the above advice holds. For our MAVs we fit a model to their response to attitude commands using recorded attitude commands and attitude measurements. This is processed in Matlab by the scripts found in [MAV System Identification](https://github.com/ethz-asl/mav_system_identification). The model information is needed by our [Model Predictive Controller](https://github.com/ethz-asl/mav_control_rw). For more information see the [Controller Tuning page](https://github.com/ethz-asl/mav_tools_public/wiki/Controller-Tuning)