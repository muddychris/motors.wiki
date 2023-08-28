# 48v 120 degree Brushless Motor Controller

Starting annotating the controller leads with a lots of inspired guesswork and empirical evidence.

## Motor supply and outputs

The Green/Yellow/Blue wires with terminal connectors are the 3-phase outputs to the motor.

The Red wire with terminal connector is the +48v supply from the battery to the motor drive circuit.

The Black wire with the terminal connector is the 0v supply from the battery to the core electronics and the motor drive circuit.


## The single red lead with spade connector

Is the +v input to the core electronics of the controller.

![IMG_3689](https://github.com/muddychris/motors/assets/29089178/f1835247-e65f-4208-a7a0-ba9f761e3b3e)

## Throttle input

The centre pin (yellow) of the throttle connector on the controller is connected to the 0v black lead of the motor connections.
When +48v is supplied to the Red spade connector and 0v to the Black terminal connector, the right most pin (red) of the throttle connector has +5v.
The third pin (green) must be the signal in.


## The controller

![IMG_3694](https://github.com/muddychris/motors/assets/29089178/b88eff3d-a8b9-46e5-96c0-dce38f5c76e7)


