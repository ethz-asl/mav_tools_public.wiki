This page outlines the power system that is being utilized in many of our MAVs. 

**Note: no one with power electronics experience / qualifications has ever looked at the presented circuit. It seems to work but we never leave the MAVs plugged in unattended in case it fails and causes a fire.**

The features of the power module are as follows:
* Allows running the system off a battery or power-supply
* Provides power at the required voltage for the Pixhawk, motors, ESCs, computer and any sensors/actuators.
* The setup also allows the Pixhawk to measure the current being drawn. Finally and importantly it allows the changing of batteries

![Power box](images/jay_power_system/done.JPG)

## The Full MAV Connector
This connector powers the entire system. The systems connected to this plug will accept voltages in the range of 7.2V to 16.8V and may draw up to 90A. Due to the ESC's utilizing regenerative braking to slow the motors, the system may also discharge up to 90A. This high current draw and the potential for the system to output power means you should only power this connector using LiPo batteries.

## The Nuc Only Connector
This connector only powers the Nuc. It bypasses the Pixhawk power converter and so the Pixhawk cannot measure the current drawn through this plug. The systems connected to this plug will accept voltages in the range of 7.2V to 21V and may draw up to 4A.

## Dual Power and Hot Swapping
Both power connectors can be connected simultaneously without issue. In these cases the Nuc will be powered off the one with the highest voltage. The adapted Nuc power supply runs at 19V, so the system will always prefer to draw from it over the batteries. This can be used to hot-swap batteries without powering down the Nuc. Note that if the Nuc is connected to the Pixhawk through USB, it will also not lose power. However, it will momentarily display a low voltage warning during the switch.

## Limiting Modules
* The maximum current draw of 90A is imposed by the Pixhawk current sensor. Without this module the system can draw up to 150A, before being limited by the ESCs and motors.
* The maximum voltage of 16.8V is imposed by the motors, the next limiter is the Pixhawk power supply that accepts up to 18V. After this the limit is the BEC that accepts up to 21V.
* The minimum voltage of 7.2V is imposed by the BEC.

## Batteries and Flight time
The fully loaded MAV weighs approximately 2.3 kg (including one battery) and draws 15A at hover. This means the motors are lifting around 10.0 grams per watt. We use 14.8V, 5000 mAh batteries that weigh 500g. As the batteries can only be safely discharged to 1/3 capacity this gives a theoretical hover time of around 10 minutes with one battery and 18 minutes with two.

# Parts
The power box contains the following parts
* [3D printed bottom plate](https://github.com/ethz-asl/mav_parts/blob/master/jay/power_box_bottom.stl)
* [3D printed walls](https://github.com/ethz-asl/mav_parts/blob/master/jay/power_box_walls.stl)
* [3D printed lid](https://github.com/ethz-asl/mav_parts/blob/master/jay/power_box_lid.stl)
* [12V 4.5A UBEC 2-5S Lipoly (7.2-21V)](https://hobbyking.com/en_us/12v-4-5a-ubec-2-5s-lipoly-7-2-21v.html)
* [Pixhawk Power Module](https://pixhawk.org/peripherals/power_module)
* [19V 65W Nuc Power Supply](https://click.intel.com/19v-power-adapter-and-4-plug-attachments-2198.html)
* [XT90 Male Connectors](https://hobbyking.com/en_us/nylon-xt90-connectors-male-5pcs-bag.html) x2
* [XT90 Female Connector](https://hobbyking.com/en_us/nylon-xt90-connectors-female-5pcs-bag.html)
* [XT90 Holder](https://hobbyking.com/en_us/cnc-xt90-connector-holder-for-deck-mounting.html) x2
* Schottky diodes (2 in 1 pack)
* 12 AWG wire

# Circuit

The power circuit is very simple and shown in the image below.

![Circuit diagram](images/jay_power_system/circuit.JPG)

The Pixhawk is powered through the Pixhawk power module, the Nuc is powered through a 12V BEC and the power to the ESCs/motors passes through the current sensor in the Pixhawk power module. Shottky diodes are used between the connectors and the BEC to allow both to be connected at the same time without one power source discharging into the other.

The real life version of this circuit is shown in the image below.

![super messy real circuit](images/jay_power_system/real_circuit.JPG)

# Construction

A CAD drawing of the power box is shown in the image below.

![CAD of power box](images/jay_power_system/full_cad.JPG)

It sits at the back of the MAV on top of where the contacts for the battery connector are. This allows these wires to be soldered on internally reducing the clutter a bit. It is held in place in two ways. The first is the groves in the lid that fit into gaps in the top plate of the firewheel. The second is the bottom section which goes under the bottom plate of the firewheel. This is screwed through the bottom plate into the rest of the power box. Note that there are no holes in the firewheel at two of the screw hole locations, these must be drilled. These holes will go through a power plane and into a ground plane and so **ONLY PLASTIC SCREWS SHOULD BE USED TO CONNECT THE POWER BOX AT THESE LOCATIONS**.
To prevent the XT90 connectors pushing in or pulling out, these are attached to the bottom section using clips. A CAD drawing of the bottom plate with these clips bolted on is shown below.

![CAD of power box bottom plate](images/jay_power_system/bottom_plate.JPG)

A real life version of the power box during assembly is shown below

![power box during assembly](images/jay_power_system/during_assembly.JPG)

# Power supply
The power supply was made by taking a standard Nuc power supply and cutting the connector at the end off. This connector was soldered into the power box above. The power supply then had a female XT90 connector soldered on in its place. Any power supply that outputs between 7.2 and 21V and at least 3.4A will work. However, to ensure the system drains from it in preference to a battery it should output more than 16.8V.

# Tips for assembly
Aka, all the things I screwed up during assembly

* 3D printed PLA has a low melting point and being vaguely near a soldering iron is enough to cause it to warp.
* When soldering the XT90 connectors the plastic will become softer and the contact pins may move inside the housing. To prevent this plug it into a female while soldering them.
* The XT90 connectors can be pushed into the housing after soldering, this gives you some more space to work and prevents you melting the housing.
* There is not much space between the outside of the XT90 connectors and the housing walls, consider the angle your wires will come out of the connectors to make sure they will fit.
* The plane that the wires are soldered to is not very well attached and can tear off (if this happens scratch through the paint to create a new pad).
* Power circuits are very good at conducting heat away from the solder, get a powerful soldering iron with a fat tip.
* There is very little free space once all the components are in the box and 12 AWG wire can be difficult to bend so plan your layout before soldering each part.
* There will be a lot of current going through this circuit and it is difficult to access. You should use plenty of solder and tape/heat shrink all the contacts so a bump can't break a connection or short anything.
* The additional holes drilled in the firewheel go through a power plane into a ground plane. For this reason it is strongly recommended you only use plastic screws in these holes.
* Run the Nuc power connector through its hole before you solder it.
* Do some sanity checks with a volt-meter before plugging in a battery, if you short positive and negative with a big Lipo things will catch fire.