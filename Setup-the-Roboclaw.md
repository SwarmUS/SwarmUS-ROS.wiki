# Roboclaw setup
This page is guide on how to setup the Roboclaw motor controllers with our configuration. This configuration could have been done though ROS with more work but 

## Requierements
You will need to:
- Clone the [SwarmUS-ROS repo](https://github.com/SwarmUS/SwarmUS-ROS)
- Download Motion Studio from BasicMicro [link](https://www.basicmicro.com/downloads) (Windows). 
- Have a Roboclaw board
- A micro usb cable to link the roboclaw to our computer
- A power source to power the Roboclaw via the main voltage terminals or the logic voltage pins. See the [datasheet](https://downloads.basicmicro.com/docs/roboclaw_datasheet_2x30A.pdf) for the connection and the voltage level

## Setup
1. If the setup is made while the roboclaw is controlling real actuators, safety measures should be take to ensure that the robot can't do any harm if the motors are set to full speed (ex: putting a wheeled robot on a stand so the wheels won't touch the ground).
2.Connect the power to the Roboclaw. A green LED should light up to indicate that it's powered. If a red LED is light up, look at the error definition in the [Roboclaw user manual](https://downloads.basicmicro.com/docs/roboclaw_user_manual.pdf) in the **Status LEDs** section.
3. Connect the USB cable from the roboclaw to the computer
4. Launch BasicMicroMotionStudio and connect to the roboclaw buy clicking on the "Connect Selected Uni"button. You should see the following page:
![](graphics/motion_studio_tutorial/main_page_unconnected.png)
5. Update the firmware if needed:
![](graphics/motion_studio_tutorial/main_page_firmware_update.png)

For the next step you can either load our configuration for a roboclaw 2x30A for a Pioneer 2DX or do your own setup.

### Loading config
1. Go to _File->Load Settings_: ![](graphics/motion_studio_tutorial/load_config.png)
2. Go to where you cloned the SwarmUS-ROS repo. Then go to SwarmUS-ROS/src/swarmus_pioneer/config. You should see 2 config files:
![](graphics/motion_studio_tutorial/load_config_file.png)
The two configs have the same general settings for the serial communication, battery voltages, max currents and encoder configuration. They differ on the parameters of their velocity PID. The _roboclaw_1st_pioneer.cfg_ PID was configured with the auto tune function and represents a more agressive controller without overshoot compared to the _roboclaw_slow_config.cfg_ which was manually tuned with a lower speed limit and acceleration. I suggested to use the _roboclaw_1st_pioneer.cfg_ config since the low speed behavior needed will be handle by a ROS node.

