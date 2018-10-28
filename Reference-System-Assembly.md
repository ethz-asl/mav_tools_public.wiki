This page gives an overview of the assembly of our current F450 based platforms. 
**This document simply presents what we have done, and should not be taken as a build guide.**
 Do not expect that everything will fit together and work without debugging. We will also not be able to provide support for any issues you encounter with these platforms (and you will encounter many issues).

# Design idea
The main motivation behind this system was to build a small easily repairable quadcopter that could be quite flexible in its sensor and computation setup. Some of the features of this design are:
* Constructed from hobbyist and 3D printed parts.
* The entire core including the sensor mounts is damped.
* Front and bottom sensor mounts.
* Onboard laptop grade computational power
* Nominal weight of 2.5 kg (including 800g battery and sensors).
* Flight time of around 15 minutes
* High payload for its size. Maximum payload tested (in addition to battery, sensors, etc) has been 1.2 kg.

| Our three current platforms. Top: Nduk equipped with ADIS16448 IMU, triggered Chamelon 3 camera and Nvidia TX2. Left: Loon equipped with a ADIS16448 IMU, triggered realsense r435 and Intel NuC. Right: Sheep equipped with a Skybotics IMU, GPS and Intel NuC.  |
| ------------- |
| ![img_20181015_145927](https://user-images.githubusercontent.com/730680/47608904-b5062200-da35-11e8-9c29-4038ac623501.jpg) |

Note the images below are from a mix of four assemblies. An original one with red PLA parts, a second iteration with white parts, then two further ones with grey nylon parts. Small differences exist between part versions, however the shown assembly instructions should (hopefully) hold for the final versions of the parts in this repo.

All parts are attached using M2.5 bolts (though if you use enough force M3.0 also work). While the original (red and white parts) design had metal threaded sections melted into the 3D printed plastic, we now just tap the screws directly into the plastic.

# Partlist
| No.  | Description | Weight[g] |  Qt. | Purchase |
| ------------- | ------------- |  ------------- |  ------------- | ------------- |
| SFS_1	| DJI Flamewheel F450	| 282 |  1 | [Unmanned Tech](https://www.unmannedtechshop.co.uk/f450-quadcopter-frame-with-integrated-pdb/) |
| SFS_2	| 3D printed Pixhawk / Battery Housing| 150 | | |
| SFS_3	| Silicone GC5 Vibration Dampers	| 10 | | [RS](https://uk.rs-online.com/web/p/anti-vibration-pads-chips-tape/0474830/) |
| SFS_4	| 3D printed  Intel NUC Housing	| 122| | |
| SFS_5	| Landing Gear	| 92| 1 | [Hobbyking](https://hobbyking.com/en_us/cnc-carbon-fiber-dji-phantom-landing-gear.html) |
| EPS_1	| Battery	| 804 | | [Hobbyking](https://hobbyking.com/en_us/multistar-high-capacity-4s-10000mah-multi-rotor-lipo-pack.html) |
| EPS_2	| ESC	| 35 | | [Hobbyking](https://hobbyking.com/en_us/blheli-s-35a.html) |
| EPS_3	| KDE2315XF-965	| 64 | 4 | [KDEDirect](https://www.kdedirect.com/collections/uas-multi-rotor-brushless-motors/products/kde2315xf-965) |
| EPS_4	| 1045 Props | 6 | | |
| OBC_1	| Intel Nuc	| 204.1| | |
| OBC_4	| Pixhawk | 38 | | [mRo](https://store.mrobotics.io/Genuine-PixHawk-Flight-Controller-p/mro-pixhawk1-minkit-mr.htm) |
| OBC_5	| Power Modules	| 28.4 | | [mRo](https://store.mrobotics.io/product-p/mro-acsp7v10-mr.htm) and [Hobbyking](https://hobbyking.com/en_us/12v-4-5a-ubec-2-5s-lipoly-7-2-21v.html)  |
| OBC_6	| Receiver	| 20 | | [Hobbyking](https://hobbyking.com/en_us/frsky-x8r-8-16ch-s-bus-accst-telemetry-receiver-w-smart-port-no-antenna-cover-eu-version.html) |
| OBC_7	| Frsky telemetry converter	| 20 | | [CraftsandTheory](http://www.craftandtheoryllc.com/store/ct-telemetry-cable-for-frsky-radios/)
| PYL_1	| VI Sensor	| 117 | | |

# Assembly
## Assembling the top frame

### Assembly steps
| Assemble each of the arms. This involves mounting the motors, attaching bullet connects, running the wires through heatshrink and zip-tying in place as shown |
| ------------- |
| ![arm_assembly](https://user-images.githubusercontent.com/730680/47608309-d530e380-da2b-11e8-93a4-ba8700fe26a2.jpg) |

| Attach all of the arms to the core |
| ------------- |
| ![fourarms](https://user-images.githubusercontent.com/730680/47608327-0d382680-da2c-11e8-9fd3-f5c367204755.jpg) |

| Attach the computer, in this case a NuC. (Note for the TX2 build you should attach the internal UART connector first). |
| ------------- |
| ![computer_case](https://user-images.githubusercontent.com/730680/47608358-7d46ac80-da2c-11e8-9d46-f3409d64adad.jpg) |

## Assembling the landing gear

| Remove the stock hip bracket and attach the 3D printed one. Note that if large ground clearance is not needed the stability of the landing gear can be improved by cutting the carbon fiber legs in half (done for most of our systems).  |
| ------------- |
| ![landing_gear](https://user-images.githubusercontent.com/730680/47608381-fe05a880-da2c-11e8-822d-eca25754397f.jpg) |

## Preparing the ESC
| Solder bullet connectors to 85 mm long 18 AWG wires. Make 12 cables |
| ------------- |
| ![wires](https://user-images.githubusercontent.com/730680/47608420-aae02580-da2d-11e8-9980-b8de2c69540e.jpg) |

| Solder all cables to the motor outputs of the ESC |
| ------------- |
| ![all_attached](https://user-images.githubusercontent.com/730680/47608421-ae73ac80-da2d-11e8-8dfa-b4ed6d116948.jpg) |

## Assembling the core

|1. Attach the ESC  |
| ------------- |
| ![core_esc](https://user-images.githubusercontent.com/730680/47608449-4c677700-da2e-11e8-9c3e-9c4897fc033c.jpg) |

| 2. Attach the Pixhawk to the top of the core with double sided tape |
| ------------- |
| ![step2 1](https://user-images.githubusercontent.com/730680/47608450-4f626780-da2e-11e8-8209-cdd8998b213f.jpg) |

| 3. Connect ESC signal wires as the following image and table|
| ------------- |
| ![pinout](https://user-images.githubusercontent.com/730680/47608472-9bada780-da2e-11e8-8f37-25dba9c89e1b.jpg) |

| No. | ESC | No. | Pixhawk Main Input |
| ------------- | ------------- |  ------------- |  ------------- | 
| 1 | S1 | 4	| Main 4 |
| 2 | S2 | 1 |  Main  1 |	
| 3 | S3 | 3 | Main 3 |
| 4 | S4 | 2 | Main 2 |

| 4. Apply gel dampers where the sticky side should face the 3D printed core |
| ------------- |
| ![gel_dampers](https://user-images.githubusercontent.com/730680/47608471-9bada780-da2e-11e8-8fd0-d85cfab3dc62.jpg) |

## Assembling the Bottom Plate
| Screw the damper holding plates and hip joints into the bottom plate. Note the top and bottom 3D printed pieces screw together |
| ------------- |
| ![bottom_plate_bottom](https://user-images.githubusercontent.com/730680/47608562-d6640f80-da2f-11e8-923b-03afb89becd6.jpg) |
| ![bottom_plate_top](https://user-images.githubusercontent.com/730680/47608574-f72c6500-da2f-11e8-9ae0-9f9eac6b64e4.jpg) |

| The above design uses a custom cut 2.5mm carbon fiber bottom plate. The standard PCB can also be used, however an additional top mount for the landing gear is needed. The system will also crack this PCB on the first hard landing. |
| ------------- |
| ![pcb_bottom](https://user-images.githubusercontent.com/730680/47608605-8a659a80-da30-11e8-855c-42c56af37188.jpg) |

## Assembling the Power box
| Build up the [specified power module](https://github.com/ethz-asl/mav_tools_public/wiki/Hot-swap-Power-Module) (note this one has an XT60 connector that was later removed so that the system could be soldered directly to the ESC) |
| ------------- |
| ![power_module](https://user-images.githubusercontent.com/730680/47608676-a7e73400-da31-11e8-9371-c7265f94c9d9.jpg) |

| Place the power module in the power box and connect (or solder as shown) to the ESC. |
| ------------- |
| ![attaching_power](https://user-images.githubusercontent.com/730680/47608695-044a5380-da32-11e8-831b-ec499fc5cb24.jpg) |

| Screw the Power box to the core. Then place the RC receiver, PX4 buzzer and power module in the box and find a layout where they all fit without putting strain on any of the wires. Note the XT90 connectors are held in place by a screw that presses against their top, don't do this too tight or you will block the battery from plugging in. |
| ------------- |
| ![power_box_fitting](https://user-images.githubusercontent.com/730680/47608724-61460980-da32-11e8-98d6-f8606f44ba7f.jpg) |

| Attach the lid. (This version is for a TX2, which is powered by the two wires sticking out the top). |
| ------------- |
| ![lid](https://user-images.githubusercontent.com/730680/47608743-c3067380-da32-11e8-80ce-3c2c7e2607eb.jpg) |

## Putting it all together

| Sandwhich the bottom plate between the core and the battery holder and screw together. |
| ------------- |
| ![img_20181008_140047](https://user-images.githubusercontent.com/730680/47608763-44f69c80-da33-11e8-85a7-5fb9734779cf.jpg) |

| Attach any front sensor and all of the PX4 wiring (power, telemetry, etc). Then attach the top half screwing the arms into place. Add a square of foam to the battery compartment to ensure the battery has a snug fit. |
| ------------- |
| ![img_20181008_183743](https://user-images.githubusercontent.com/730680/47608795-cb12e300-da33-11e8-9092-c47dd27f7b14.jpg) |
