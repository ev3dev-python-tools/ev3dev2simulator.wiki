Welcome to the ev3dev2simulator wiki! This page contains the user manual showing how the simulator can be used. For information on how the simulator internally works, please consult [the technical specification](https://github.com/ev3dev-python-tools/ev3dev2simulator/wiki/Technical-Specification).


# User manual

The ev3dev2simulator allows code designed for Lego Mindstorms EV3
robots to be executed in a virtual environment without any modifications
to the code. After running the simulator, a user can run multiple Python
applications as if they run on a [Lego Mindstorms EV3 Brick](https://www.lego.com/en-us/product/ev3-intelligent-brick-45500) with the exact same scripts. The simulator will request a script for each brick that is configured in the simulator. The simulator is designed specifically to simulate bricks running the
operating system [ev3dev](https://www.ev3dev.org/) and its corresponding [ev3dev Python
library](https://github.com/ev3dev/ev3dev-lang-python). The second version of this library is called 'ev3dev2'.

The simulator can be configured to simulate multiple robots that each consist of multiple bricks. Multiple bricks on a robot are useful to allow additional sensors and actuators to be connected. The software created by the user that would be run on a brick, now does not connect to the normal ev3dev API/library that is installed on an actual brick, but uses a fake ev3dev API that is provided with the simulator. This fake API automatically connects to the simulator.


## Getting started

The only prerequisites for the simulator are python 3.7 and pip. Installation instructions for Python can be found [here](https://docs.python.org/3/using/index.html). Simulating robot sound works out of the box for Windows and macOS users. Linux user need to install [espeak](http://espeak.sourceforge.net/).

The simulator is installed with pip using the following command:
```sh
pip install ev3dev2simulator
```
After installation, the simulator can be run with the command:
```sh
ev3dev2simulator
```

Based on the configuration of the simulator, it will tell which brick should be connected, e.g, which script should be run. Run the python script that would normally be run on the brick. An example that works with the default configuration is shown below. The fake ev3dev2 module will handle the connection with the simulator.

```python
#!/usr/bin/env python3

from ev3dev2.motor import MoveTank, OUTPUT_A, OUTPUT_D, SpeedPercent
from ev3dev2._platform.ev3 import INPUT_2
from ev3dev2.sensor.lego import ColorSensor

def drive():
    tank_drive.on(SpeedPercent(30), SpeedPercent(30))


tank_drive = MoveTank(OUTPUT_A, OUTPUT_D)
cs = ColorSensor(INPUT_2)

drive()
while True:
    if cs.color != 6:
        tank_drive.stop()
        tank_drive.on_for_rotations(SpeedPercent(-35), SpeedPercent(-35), 1)
        tank_drive.on_for_degrees(SpeedPercent(40), SpeedPercent(0), 300)
        drive()
```

## Configuring the simulator

The simulator is configured with command line options. The most import option is the desired playing field. The playing field configuration describes the dimensions of the playing field, the robots and additional obstacles that are in the virtual world. By starting the simulator with `ev3dev2simulator -t config_large` a playground with a bigger robot is opened. All included playing fields are: 

* 'config_small', a small playing field with a small mars rover, three lakes and a bottle.
* 'config_small2', same as 'config_small', but with two small mars rovers.
* 'config_large', a big playing field with a large mars rover (one with two bricks), three lakes with holes, and two rocks, of which one can be pushed and one is too heavy to be pushed.
* 'config_large2', same as 'config_large', but with two big mars rovers.

Using your own playing field is also possible. A playing field is described by a '.yaml' file. Start the simulator with `ev3dev2simulator -t <relative path to your .yaml file>`. An example file can be found [here](example_world_config.yaml). Two standard playing fields are shown below.

<img src="img/small.PNG" height="280" />
<img src="img/large.PNG" height="280" />

All possible command line options are shown below.

```
usage: ev3dev2simulator [-h] [-V] [-t SIMULATION_FILE] [-2] [-f] [-m]

optional arguments:
  -h, --help            show this help message and exit
  -V, --version         Show version info
  -t SIMULATION_FILE, --simulation_file SIMULATION_FILE
                        Path to the configuration file. Defaults to
                        config_small
  -2, --show-on-second-monitor
                        Show simulator window on second monitor instead,
                        default is first monitor
  -f, --fullscreen      Show simulator fullscreen
  -m, --maximized       Show simulator maximized
```

## Using the simulator

After settings up the simulator and starting the brick scripts there are several ways to influence the simulator. The following key binding are available:
* q : quit the simulator
* m : maximize simulator window
* f : show simulator fullscreen (toggle)
* t : toggle screen on which to show simulator in fullscreen mode. 

The cursor can be used to drag robots and obstacles or to resize the playing field. Left-click dragging, moves objects to a different position, right-mouse dragging rotates objects. Dragging the outer border of the window rescales the window. 

To reset the playing field, all scripts controlling bricks should be stopped. If you want to change the script of a brick, stop the current script. The simulator will request the start of a script for the brick that was stopped.

## Bluetooth

To support communication between bricks, the [PyBluez](https://github.com/pybluez/pybluez) BluetoothSocket is also simulated by the ev3dev2simulator. The Bluetooth connection is simulated using a regular TCP/IP socket as shown in the figure below. To use Bluetooth, import the globally available module using `import bluetooth`. An example on how to use Bluetooth can be found [here](https://github.com/ev3dev-python-tools/ev3dev2simulator/blob/internship-niels-okker/testprograms/BluetoothHelper.py). 

<img src="img/image5.png" height="200" />