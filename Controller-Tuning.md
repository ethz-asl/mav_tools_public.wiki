Tuning the control of your system can be divided into three separate steps

1) Low level attitude tuning
2) System ID
3) High level MPC tuning

# Low level attitude tuning

In our systems we make use of either DJI, Asctec or PX4 based systems. As we buy the DJI and Asctec systems as complete off the shelf systems the low-level attitude tuning has been done for us and unless you change things substantially can usually be skipped.

## PX4 tuning
Detailed information on tuning the PX4 attitude controller can be found [here](https://docs.px4.io/en/advanced_config/pid_tuning_guide_multicopter.html). As a rule of thumb set I and D to 0.0 and increase P until the system begins to shake. Then slowly increase D to compensate. Only after you have good performance with P and D should you add a little I to compensate for small static offsets. Keep in mind that a research platform will only fly slow smooth paths (when compared to FPV racing drones) and so doesn't need to be tuned right to its performance limits.