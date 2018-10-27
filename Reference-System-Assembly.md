This page gives an overview of the assembly of our current F450 based platforms. 
**This document simply presents what we have done, and should not be taken as a build guide.**
 Do not expect that everything will fit together and work without debugging. We will also not be able to provide support for any issues you encounter with these platforms (and you will encounter many issues).

Note the images below are from a mix of two assemblies. The original systems were first assembled using white PLA parts, after some flight tests some parts were modified and most of the parts were reprinted in grey nylon.

# Partlist
| No.  | Description | Weight[g] |  Qt. | Purchase |
| ------------- | ------------- |  ------------- |  ------------- | ------------- |
| SFS_1	| DJI Flamewheel F450	| 282 |  1 | [Unmanned Tech](https://www.unmannedtechshop.co.uk/f450-quadcopter-frame-with-integrated-pdb/) |
| SFS_2	| 3D printed Pixhawk / Battery Housing| 150 | | |
| SFS_3	| Vibration Dampers	| 10 | | |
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
| 1. Assemble each of the arms. This involves mounting the motors, attaching bullet connects, running the wires through heatshrink and zip-tying in place as shown |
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

| Solder the male XT60 connector cut from the power module to the power input of the ESC |
| ------------- |
| ![core_step1](images/loon_assembly/esc/finished.jpg) |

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



## Assembling the Receiver Module
| 1. Fix the buzzer on the housing |
| ------------- |
| ![module_step1](images/loon_assembly/module/step1.jpg) |

| 2. Fix the arm switch to the housing |
| ------------- |
| ![module_step2](images/loon_assembly/module/step2.jpg) |

| 3. Fix the receiver and push the antennas through the slits |
| ------------- |
| ![core_step1](images/loon_assembly/module/step3.jpg) |
| ![core_step1](images/loon_assembly/module/step4.jpg) |

| 4. Place the power circuit in to the housing. Push the XT60 connectors into the holes. |
| ------------- |
| ![core_step1](images/loon_assembly/module/step5.jpg) |

| 5. Assemble the GPS stand to the housing lid |
| ------------- |
| ![core_step1](images/loon_assembly/module/step5.jpg) |


## Putting it all together
| Assemble the receiver module with the core |
| ------------- |
| ![core_step1](images/loon_assembly/finalassembly/step0_1.jpg) |

| The electronics should be assemble according to [here]() |
| ------------- |
| ![core_step1](images/loon_assembly/finalassembly/step0_2.jpg) |

| Prepare the top frame and core assembly |
| ------------- |
| ![core_step1](images/loon_assembly/finalassembly/step1.jpg) |
| ![core_step1](images/loon_assembly/finalassembly/step2.jpg) |

| Attach the top frame assembly to the core assembly. This is done by using M2.5X20 bolts  |
| ------------- |
| ![core_step1](images/loon_assembly/finalassembly/step2_2.jpg) |

| Connect the motor leads between the motor and ESC. At this point, it is unclear which leads should connect to which. This will be changed after moving the motors. |
| ------------- |
| ![core_step1](images/loon_assembly/finalassembly/step2_3.jpg) |

| Confirm the final assembly |
| ------------- |
| ![core_step1](images/loon_assembly/finalassembly/step3.jpg) |


# Other
These are some of the modifications that should be made on the hardware

### Power System
The power system is identical with the [Jay's power system](https://github.com/ethz-asl/mav_tools/wiki/Jay's-Power-System). The resulting circuitry looks as the picture below.
![hotswapcircuit](images/loon_assembly/powersystem/finished.jpg)
Fully assembled in the housing should look like the figure below

The left over of the power supply can be used for hot swapping the battery by soldering a male XT90 connector.
![hotswap_adapter](images/loon_assembly/powersystem/nuc_supply.jpg)
