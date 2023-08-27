# 48v 120 degree Brushless Motor Controller

Starting annotating the controller leads with a lots of inspired guesswork.

## Motor supply and outputs

The Red/Black (+48v and 0v) wires with terminal connectors are the supply from the battery to the motor drive circuits.

Q how to confirm that these do NOT feed the core electronics?

The Green/Yellow/Blue wires with terminal connectors are the 3-phase outputs to the motor.

## The single red lead with spade connector

Q is this the +v input to the core electronics of the controller?

## Throttle input
I checked against a 250W controller with far fewer leads. This has only one 3 pin lead which has the same colour cables and connector as on the 1000W controller we're interested in.
So I marked this with "**" and assume this is the throttle input

## Next steps
**_Based on the assumption above AND the assumption that the black and red leads on the throttle are 0v and +v supplies (don't know yet what voltage), I am going to use ohmmeter to see if -_**
**_1) the 0v lead on the controller throttle input connects to the black motor feed_**
**_2) the +v lead on the controller throttle input connects to the red lead with the spade connector_**

Update

The centre pin of the presumed throttle connector on the controller is connected to the 0v black lead of the motor connections.

_**So please try applying battery across the 0v black lead and the red lead with the spade connector and see if you get voltage at the presumed throttle connector.**_

## The controller
![IMG_3677](https://github.com/muddychris/motors/assets/29089178/274d443f-63ff-43c6-84a0-bb685518ebc7)


