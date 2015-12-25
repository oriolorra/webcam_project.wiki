
The goal of this work is to be able to control the velocity of a motor. In order to achieve this objective it is used the equation of a simple line, which relates the velocity (rpm) of the motor to its position. The next step will be to connect the motor to a webcam and move it in different velocities depending on the position of the target element. For instance, if it is wanted to follow a human face, the closer it is the faster the webcam has to move.

As it is mentioned before, to determine the desired parameters it is used the equation below.

y = m*x + b

It is known that the motor can reach a maximum speed of 70rpm, and this is obtained at 0º. In the other hand, at 90º there is no velocity.

The slope of a line can be determined by:

m = -9/7

Afterwards, it is isolated the parameter b as follows:

90 = m*0 +b --> b = 90

To sum up, the equation of a line should look like this.

y = -9/7*x + 90

Where:
y = the input angle of the motor in degrees
x = velocity of the motor (rpm)

The used program works with ROS, then just with entering the desired value of the velocity it will automatically translate to degrees.