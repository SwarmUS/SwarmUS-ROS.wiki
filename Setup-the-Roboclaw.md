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
4. Launch BasicMicroMotionStudio. You should see the following page
