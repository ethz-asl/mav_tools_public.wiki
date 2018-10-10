Our systems always have an RC remote in the loop. This switches between the different flight modes and also allows for taking over manual control in an emergency.

# RC remotes 
We typically use [frsky taranis qx7](https://www.frsky-rc.com/product/taranis-q-x7-2/) remotes. They have been chosen as they are popular with hobbyists and fairly flexible. However, any RC remote can be used with the system. Due to their widespread use, we do not give a detailed setup guide here as many superior ones can quickly be found via google. 

## Initial setup
While you can follow a guide to setup your remote an alternative option is just to load the settings file given in this repo onto your remote via usb.

## Telemetry
The use of the FrSky remotes means you can also get telemetry, such as battery voltage on your RC remote. See this [PX4 guide](https://docs.px4.io/en/peripherals/frsky_telemetry.html) to set it up. 

## Control layout
In addition to the control sticks we bind the following switches

* **KILL SWITCH** - Usually bound to the large back Left switch. When enabled this switch disables all actuators. Note, unlike the standard PX4 firmware in our fork this switch also disarms the system when switched.
* Offboard Switch - Usually bound to the top right switch. When enabled the PX4 passes control of the system to the attached external computer.
* Flightmode Switch - Usually bound to the top left switch. When disabled the system is controlled in attitude mode, when enabled the system is controlled in position mode.

# Control modes
Through combinations of the above switches a range of flight modes are available.

* **Full manual** - The offboard switch is disabled and the user flys with the RC remote in attitude mode.
* **Manual through the companion computer** - The offboard switch is enabled, but the flightmode switch is disabled. The system is flown in attitude mode but the companion computer is in the loop. All rc commands are passed to this computer, which uses them to calculate the desired attitude before sending it back to the autopilot. The companion computer must continually send commands or the system will fallback to full manual. Usually only used for sysid flights.
* **Position control** - The offboard and flightmode switches are enabled. The system will hold position or follow a carrot whose position is given via the RC remote. A system pose must be continually sent to the autopilot or it will fallback to manual through the companion computer.
* **Companion computer controlled** - Enabled via a service call and requires the system to already be in position control mode. Trajectories sent to the MPC controller on the companion computer are tracked. Moving any RC stick by more than 10% causes the system to revert to position control mode.