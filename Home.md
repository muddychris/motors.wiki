# Chris's brushless motors information sharing wiki

We'll use this wiki to share and build up a body of knowledge of how to use the 48v hub motor, controller and throttle

## Current state of knowledge

We have 3 components, no documentation, no wiring diagram and no wiring loom. We don't even have a example machine to reverse engineer from.

## Wiring loom

It would be wise to assume that any wiring loom between the components may split out connections over multiple connectors. For example, the throttle connector has 5 pins but the controller has only a 3 pin connector for the throttle.

## Throttle
![IMG_3672](https://github.com/muddychris/motors/assets/29089178/eda69bc5-86d6-4198-b8ee-bf8587acf3c7)

The throttle unit has a red push button and a twist grip throttle.

The button is a latching push on/push off switch, connected to the x and y wires  ; Its purpose is unknown.
Q does the button interact with the throttle in anyway?

Checks with an ohmmeter indicates that the throttle is not a simple variable resistor/potentiometer.
Applying +5v to the red and black leads resulted in an output voltage close to 5v which did not change with rotation of the throttle.

Q does the throttle generate a PWM output? (need an oscilloscope to prove this)




