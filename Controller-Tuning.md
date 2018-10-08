Tuning the control of your system can be divided into three separate steps

1) Low level attitude tuning
2) System ID
3) High level MPC tuning

# Low level attitude tuning

In our systems we make use of either DJI, Asctec or PX4 based systems. As we buy the DJI and Asctec systems as complete off the shelf systems the low-level attitude tuning has been done for us and unless you change things substantially can usually be skipped.

## PX4 tuning
Detailed information on tuning the PX4 attitude controller can be found [here](https://docs.px4.io/en/advanced_config/pid_tuning_guide_multicopter.html). As a rule of thumb set I and D to 0.0 and increase P until the system begins to shake. Then slowly increase D to compensate. Only after you have good performance with P and D should you add a little I to compensate for small static offsets. Keep in mind that a research platform will only fly slow smooth paths (when compared to FPV racing drones) and so doesn't need to be tuned right to its performance limits.

## System ID
In order to use an MPC to control the system we need a model of the system. In this section we will look at how to generate the system information needed by our [mav_control_rw}(https://github.com/ethz-asl/mav_control_rw) controller, which uses a 1st order system model to estimate the systems attitude tracking response, and a 2nd order model to estimate disturbances.

### Data collection
We will need to record the commanded system attitude and the estimated attitude. When using mav_control_rw and PX4 this is done as follows.

1) Use one of the provided example launchfiles to start mavros and mav_nonlinear_mpc
2) On the RC remote put the system into offboard mode. This will put the mpc infrastructure in the loop making any commanded attitude sent to the system visable to ROS on the topic `mavros/setpoint_raw/roll_pitch_yawrate_thrust`.
3) Put the MPC into RC teleop mode (usually done through the RC remote). This is done as we can't use the MPC before the sysid is done (and also lets us fly without a position estimate). In this mode the MPC just scales and passes through RC stick commands.
4) Record the commanded attitude as well as the PX4 estimated attitude (`mavros/setpoint_raw/roll_pitch_yawrate_thrust` and `mavros/imu/data`, note they may be in a namespace)
5) Fly the system for a few minutes recording the data, try to fly a range of roll and pitches so that all normal flight characteristics can be observed. Yaw is not explicitly modeled in the MPC so does not need identification in the same way.

### Data Processing
We use the a standard Matlab toolbox for model fitting. This is done by the [mav_sysid.m](https://github.com/ethz-asl/mav_system_identification/blob/master/mav_sysid/mav_sysid.m) in our [mav_system_identification repo](https://github.com/ethz-asl/mav_system_identification)

Once run it should produce a series of graphs as well as a print out of the needed parameters. An example of the roll response is shown below.

![roll response](https://i.imgur.com/Eby1GL7.jpg)

The estimated response should closely match the actual. As a rule of thumb if the given fit percentage isn't at least 70% something has gone wrong. If everything looks good just copy the needed 1st order parameters into your `nonlinear_mpc.yaml` file and the 2nd order parameters into your `disturbance_observer.yaml` file.

### Thrust
The MPC also needs to know the systems thrust constant (`thrust = thrust_constant * rotor_speed^2`) and mass. The thrust constant can be obtained from the measured acceleration, however it is also pretty quick to work it out experimentally. Just turn off the disturbance rejectors and integrators in the MPC, if the system hangs above the setpoint the constant is too low, if it hangs below it is too high. A word of warning, if your thrust constant is too low by a very large margin your system will ignore all commands and power straight into the ceiling. The thrust constant depends on battery voltage and the above relationship between thrust and rotor speed is over simplified, so don't worry about getting the number perfect.