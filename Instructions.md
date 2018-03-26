# Connecting Prescan and the 401CR
As of the writing, this:
1. "Attaches" the simulator to one Prescan car model
2. Allows the Prescan car to respond to user input through the steering wheel, brake and throttle
3. Outputs steering wheel, throttle, and brake values to iMotions over UDP

The setup involves changing settings in the Prescan GUI and editing the Simulink model.  
  
**NOTE:** This will only work for car models which can use 3D dynamics. I know the BMW X5 can use this, and there are many others, but I don't have a list.
## Prescan settings
1. Open a Prescan scenario
2. Decide which car model (Actor) will be attached to the simulator -- note its name
  * Experiment Components can be viewed in the upper right corner of the GUI under Actors or in the scenario layout
3. Open the object configuration pane by right clicking on the object in the layout or its name in the Experiment Components pane and selecting "Object Configuration..."
4. Settings to change, in this order. Under...
    * Trajectories: Delete any trajectories in the right-hand pane by right-clicking on them and selecting "Delete"
    * Dynamics: Select "3D Simple"
      * If this is not an option, select a different car model
    * Animation: Check the box for "Wheel Displacement"
    * Driver Model: Select "Game Controller"
      * Game Controller: Custom
      * **NOTE:** If Game Controller is greyed-out, select Path Follower first, then Game Controller
5. "OK" changes to close window
6. From the Prescan GUI menubar, select Experiment -> Simulation Scheduler...
7. Change these settings: Under...
    * Simulation Core: Simulation Time Scale = 1
    * Dyn & Ctrl World: Target update rate = 300 Hz
    * Visual World: Target update rate = 50 Hz
8. "OK" changes to close window
9. Build the Prescan scenario using the Build button on the toolbar. It has a hammer on it.

## Simulink changes
1. Click (mostly) green button two icons to the right of Build, "Invoke Simulink Run Mode". This will open Matlab after a few moments.
2. Matlab will likely throw an error about prescan_startup. Ignore it.
3. Use the file browser pane to navigate to your experiment directory.
4. Double click *<your_experiment>*_cs.mdl to open the simulink model.
5. Click the "Regenerate" button to the right of the Prescan icon block in simulink. Wait for regeneration.
6. Scroll to find the actor which you modified earlier, and double click on its icon to open its model.
7. In a separate window, open simulator_control_blocks.mdl. This file is in Desktop->401CR_UDP on the simulator and should be in this git repo.
8. In the actor model, find the block labelled "HID_Control". It has one input, [Vx], labels Steering, Throttle, Brake, ..., and is often at the bottom of the left hand side.
9. Select the block by clicking on it, then use the delete key or right click and select "Delete" to remove it.
10. Copy the HID_Control block from simulator_control_blocks.mdl and put it in the now empty place. Take care to reconnect all the "wires" in the same way. If you are lucky, it will slot right in.
11. In the actor model, find the block labelled "SELF_Demux". It has one input, SELF_*<actor_name>*, labels x[m], y[m], z[m], ..., and is often at the top of the left hand side.
12. Copy the "Send to Control Comp" block from simulator_control_blocks.mdl and paste it in a free space to the right-ish of the SELF_Demux block.
13. Make the following connections from SELF_Demux to the Send block:
  * Rotx[deg] -> In1
  * Roty[deg] -> In2
  * Heading[deg] -> In6
  * **NOTE1:** You may have to delete small ground blocks from the outputs of SELF_Demux to make the connection
  * **NOTE2:** In3 - In5 remain unconnected as of now.
14. Done! To run the simulation, click the big green play button in the Simulink toolbar.

## iMotions Connection
To receive throttle, brake, and steering wheel data, the control block must be editted and a script must be run on the iMotions computer (which must be on the wahoo wifi network)

1. Double click the Send to Control Comp block to open it.
2. In the upper righthand corner is a UDP Send Block with input from a joystick block. Double click to open it.
  * **Do not edit the other UDP Send block (connected to the mux)!!**
3. Edit the IP address to be the IP address of the recieving computer, keeping the single quotes. E.g. '171.27.99.3'
4. Open iMotions and add a datastream from the port listed in the python script.
5. Run the python script while a simulation is running, and the data should come in.
6. This section is vague because I don't have iMotions in front of me.

Questions? Problems? Bryan Rombach - bmr3ud@virginia.edu