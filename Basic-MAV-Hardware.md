# Basic MAV elements
These include the frame, props, motors, RC-receiver, ESCs, PDB and anything else needed to make a standard multi-copter fly. We make use of standard hobbiest parts or pre-built systems.

# Autopilot
The autopilot is the heart of a standard MAV, and in our systems takes care of a range of low level tasks including:

* Translating attitude and thrust commands into motor speeds
* Fallback attitude estimation
* Communicating with the RC remote
* Monitoring battery voltage
* Outputting IMU readings
* Camera Triggering

The system can be used with any autopilot that is able to 
1) Connect to a PC over a serial port
2) Follow roll-pitch-yaw-thrust commands given over this link
3) Perform accurate timesyncing with another computer
4) Output low-latancy, high rate IMU messages

We provide interfaces for:
* All [Pixhawk flight-controllers](https://pixhawk.org/#autopilots) through our fork of [MAVROS](https://github.com/ethz-asl/mavros)
* The (now-discontinued) AscTec research-line through the [asctec_mav_framework](https://github.com/ethz-asl/asctec_mav_framework)
* DJI platforms through [our DJI ROS interface](https://github.com/ethz-asl/mav_dji_ros_interface) 

As the Pixhawk autopilot is the only open source option above, it is the only one we recommend. In terms of physical boards, we have had good experience with the [mRo PX4](https://docs.px4.io/en/flight_controller/mro_pixhawk.html).

# On-board Computing
To eliminate issues with latency and unreliable wireless connections, our entire flight stack runs on-board our systems. Because of this a powerful on-board computer is required. Again a variety of options are possible, depending on payload:
* **[Intel NUC](https://www.intel.com/content/www/us/en/products/boards-kits/nuc.html)**: Our goto solution, offering i7 laptop grade computing in the smallest possible form factor. 
* **[Nvidia TX2](https://developer.nvidia.com/embedded/buy/jetson-tx2) with [Orbitty Carrier](http://connecttech.com/product/orbitty-carrier-for-nvidia-jetson-tx2-tx1/)**: Significantly smaller than a NUC and with a CUDA enabled GPU. However, it runs a smaller ARM processor and has limited storage.
* **[Up Boards](https://www.up-board.org/)**: the smallest and lightest option, but also the most under powered. Maintaining real-time state estimation requires significant compromises.

Note many other options are possible. However, most smaller boards run Arm processors and require custom Kernels that do not support many drivers and other needed libraries. From experience we have also found the Intel Compute Sticks are very sensitive to the input voltage.

# Visual-Inertial Sensor
Our state estimation relies on a tightly coupled camera and IMU sensor. These can be a stand-alone sensor or make use of the Autopilot's IMU. See [The Visual-Interial](https://github.com/ethz-asl/mav_tools/wiki/Visual-Inertial-Sensors) page on this Wiki for more details.

# Depth Sensing
In order to build dense maps and perform collision avoidance the system must have a source of depth estimation. The best sensor will depend on the application:
* For manipulation tasks the systems minimum range is critical, making structured light and TOF sensors ideal
* For collision avoidance, FOV is more important than accuracy and so fish-eyed stereo cameras offer the best performance
* For reconstruction, accuracy and a lack of outliers is needed. Because of this if you can afford the weight 3D lidar sensors are the best choice.

# Power Distribution
A small but crucial part of the system. Something to keep in mind during construction is that most ESCs use active braking. This dumps energy back into the battery and can result in very significant voltage spikes (30 volts plus on a 4S system). This means even if your battery is in the right range to power your on-board computer directly it is inadvisable. For an example power system layout see [here](https://github.com/ethz-asl/mav_tools_public/wiki/Hot-swap-Power-Module)

# Our Goto Setup

We make use of:
* [DJI F450 Frame](https://store.dji.com/category/f450)
* [mRo PX4](https://docs.px4.io/en/flight_controller/mro_pixhawk.html)
* [ADIS16448 IMU](http://www.analog.com/en/products/adis16448.html)
* [Intel NUC7I7DNBE](https://www.intel.com/content/www/us/en/products/boards-kits/nuc/boards/nuc7i7dnbe.html)
* [Chameleon 3 Camera](https://www.ptgrey.com/chameleon3-2)
* [Realsense D435 Depth Sensor](https://click.intel.com/intelr-realsensetm-depth-camera-d415.html)

![standard setup](https://i.imgur.com/3QFTcr3.jpg)
Left: F450 with a Realsense D435 and Intel NuC. Right: F450 with a Chameleon 3 and Nvidia TX2.