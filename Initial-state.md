The webcam_project is a project that has been created by four students of the Master on Robotics cursed in Uvic and Eurecat.

In this project we developed a system composed by two servo motors, one webcam, one Arduino UNO and two flexi sensors that work together to make a ball detection.

The project goals are:

     1.	The webcam must follow the ball in order to have it centered in the middle of the monitor screen.
     2.	By moving the motors the webcam is able to point to different directions.
     3.	Depending on the values that are read by using the flexis the ball detection is enabled or disabled. Once it's    disabled, you can control horizontal rotation with the other flexi sensor.

At this point the plastic structure, which gathers the motors, webcam and arduino together it is done. This part it is pushed in the package webcam_description in the folder of meshes. This package has also a robot made of an urdf file using the “stl”. The display of the final robot is done by calling the launch file. This opens the “rviz” and the “joint_state_publisher" and "robot_state_publisher".
Also two different applications have been created to work with arduino. One is for the servo motors and the other for the flexis.

The flexi application reads the left finger flexi sensor. If your finger is straight, the ball detection is enabled. However, if you bend your finger, the ball detection is disabled and then you can control the horizontal rotation by using the right finger flexi sensor. If your finger is straight, the webcam rotates to the right. If you bend your finger, the webcam rotates to the left. The final software implementation is still pending.

The servo motor application could be found in the folder of “pwm_arduino”. This application works with ROS and it has to enter the velocity (always inside the range of the motor) and the motor goes to this velocity. For further information read the “arduino-motor.pdf”.

Juan Pedro López
Oriol Orra
Ismael Rodriguez
Carles Oró

