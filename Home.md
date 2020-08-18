Welcome to the ev3dev2simulator wiki!

# User manual

The ev3dev2simulator allows code designed for Lego Mindstorms EV3
robots to be executed in a virtual environment without any modifications
to the code. After running the simulator, a user can run multiple Python
applications as if they run on a Lego Mindstorms EV3 Brick\[1\]. The
simulator is designed specifically to simulate bricks running the
operating system ev3dev\[2\] and its corresponding ev3dev Python
library\[3\]. The second version of this library is called 'ev3dev2'.

As the image below shows, the simulator can be configured to simulate
multiple robots that each consist of multiple bricks. Multiple bricks on
a robot are useful to allow for additional sensors and actuators to be
connected. The software created by the user that would be run on a
brick, now does not connect to the normal ev3dev API/library that is
installed on an actual brick, but uses a fake ev3dev API that is
provided with the simulator. This fake API automatically connects to the
simulator.


<img src="img/bricks_simulator_overview.png " height="400" />

A single configuration file determines the 'world' setup; it describes
the robots and additional obstacles that are in the virtual world and
what sensors and actuators are connected to the different bricks.


## Getting started

The simulator is installed with pip using:
```sh
pip install ev3dev2simulator
```
Then you can just run the simulator by running the executable:
```sh
ev3dev2simulator
```

Based on the configuration of the simulator, the simulator will tell what brick should be connected. Run the python script that would normally be run on the brick. An example that work with the default configuration is shown below. The fake ev3dev2 module will handle the connection with the simulator.

```python
#!/usr/bin/env python3

from ev3dev2.motor import MoveTank, OUTPUT_A, OUTPUT_D, SpeedPercent

def drive():
    tank_drive.on(SpeedPercent(30), SpeedPercent(30))

tank_drive = MoveTank(OUTPUT_A, OUTPUT_D)

drive()

```

## Configurating the simulator

TODO

## Bluetooth

<img src="img/image5.png" height="300" />


1.  <https://www.lego.com/en-us/product/ev3-intelligent-brick-45500>

2.  <https://www.ev3dev.org/>

3.  <https://github.com/ev3dev/ev3dev-lang-python>

4.  http://espeak.sourceforge.net/

5.  <https://arcade.academy/>

6.  <http://www.pymunk.org/en/latest>