### These are used for controlling any robot with 2 powered, forward-facing motors. The main purpose is to facilitate basic usage of 4 movements: Forwards, Backwards, Left, and Right.

`void drive_off()`

Used for shutting off both motors to stop the robot completely.

`void drive_freeze()`

Used to dynamically bring the robot to a smoother and more precise stop. Needs testing.

`void drive_clear()`

Clears the motor positions stored in the Wallaby; recommended at the beginning of each program.

`void drive(int left_speed, int right_speed)`

Drives the left and right motors at a set speed. This function is used in msleep code mainly and not recommended for anything more than testing purposes.

`void right(int degrees, double radius)`,
`void left(int degrees, double radius)`

Before using these 2 functions, check the header file to make sure that your wheel diameter and robot diameter are set according to your robot dimensions. Wallaby has precision up to about 2-3 degrees. These 2 functions turn the robot a certain number of degrees with a set radius.

`void right_speed(int degrees, double radius, int speed)`,
`void left_speed(int degrees, double radius, int speed)`

Similar to the previous 2 functions, just that the speed of the turn can be defined as well.

`void forward(int distance)`

Drives the robot forwards for a set distance in CM. The speed is currently defined in the header file (SPD_L_F and SPD_R_F). Parameter distance is a positive value. Wallaby has precision up to about 1-2 cm. 

`void forward_speed(int distance, int speed)

Drives the robot forwards a set distance in CM with a certain speed. Distance is a positive value.

`void backward(int distance)`

Drives the robot backwards for a set distance in CM. The speed is currently defined in the header file (SPD_L_B and SPD_R_B). Parameter distance is a positive value. Wallaby has precision up to about 1-2 cm.

`void backward_speed(int distance, int speed)`

Drives the robot backwards a set distance in CM with a certain speed. Distance is a positive value.

### In Testing

`void forward_gyro(int distance, int speed)`

Uses the gyro built into the Wallaby to precisely drive straight. Still in testing.