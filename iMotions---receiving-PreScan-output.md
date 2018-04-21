To receive throttle, brake, and steering wheel data, the control block must be editted and a script must be run on the iMotions computer (which must be on the wahoo wifi network)

1. Double click the Send to Control Comp block to open it.
2. In the upper righthand corner is a UDP Send Block with input from a joystick block. Double click to open it.
  * **Do not edit the other UDP Send block (connected to the mux)!!**
3. Edit the IP address to be the IP address of the recieving computer, keeping the single quotes. E.g. '171.27.99.3'
4. Open iMotions and add a datastream from the port listed in the python script.
5. Run the python script while a simulation is running, and the data should come in.
6. This section is vague because I don't have iMotions in front of me.

Questions? Problems? Bryan Rombach - bmr3ud@virginia.edu