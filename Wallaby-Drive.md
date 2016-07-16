### These are used for controlling the motors on a non-create driven Wallaby robot.

`void drive_off()`

Used for shutting off both motors to stop the robot completely.

`void drive_freeze()`

Used to dynamically bring the robot to a smoother and more precise stop. Needs testing.

`void drive_clear()`

Clears the motor positions stored in the Wallaby; recommended at the beginning of each program.

`void drive(int left_speed, int right_speed)`

Drives the left and right motors at a set speed. This function is used in msleep code mainly and not recommended for anything more than testing purposes.

`void right(float degrees, float radius)`,
`void left(float degrees, flood radius)`

Before using these 2 functions, check the header file to make sure that your wheel diameter and robot diameter are set according to your robot dimensions. Wallaby has precision up to about 2-3 degrees.

`void forward(int distance)`

Drives the robot forwards for a set distance in CM. The speed is currently defined in the header file. Parameter distance is a positive value. Wallaby has precision up to about 1-2 cm. 

`void backward(int distance)`

Drives the robot backwards for a set distance in CM. The speed is currently defined in the header file. Parameter distance is a positive value. Wallaby has precision up to about 1-2 cm.

### In Testing

`void forward_gyro(int distance, int speed)`

Uses the gyro built into the Wallaby to precisely drive straight. Still in testing.