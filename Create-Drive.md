### These are used for controlling the Create drive system using a Wallaby controller.

`int create_wait_dist(int list)`

Waits until the Create has driven a certain distance. Distance is in MM. Function returns 1 if successful and -1 if an irregular stop has occurred. This function uses the encoders built into the Create to stop the robot once it reaches the set distance.

`int create_drive_direct_dist (int r_speed, int l_speed, int dist)`

Drives both the left and right motors until they have reached the set distance. Distance is in MM. Function returns 1 if successful and -1 if an irregular stop has occurred.

`int create_right(int angle, int radius, int speed)`

Turns right at a certain angle, radius, and speed. Angle is in degrees. Radius is in MM. Speed is from 0-500. For negative speed values use create_left.

`int create_left(int angle, int radius, int speed)`

Turns left at a certain angle, radius, and speed. Angle is in degrees. Radius is in MM. Speed is from 0-500. For negative speed values use create_right.

`int create_forward(int dist, int speed)`

Drives forward a certain distance at a set speed. Distance is in MM. Function returns 1 if successful and -1 if an irregular stop has occurred.

`int create_backward(int dist, int speed)`

Drives backward a certain distance at a set speed. Distance is in MM. Function returns 1 if successful and -1 if an irregular stop has occurred.

`void create_vacuum(int speed)`

Runs the vacuum motors on the Create.

`void create_square(int speed, int time)`

Squares up the create against a flat surface at a given speed for a certain amount of time.

### In Testing

`int create_forward_pwm(int dist, int speed)`

Drives forward a certain distance at a set speed. Distance is in MM. Speed is from 0-255. Function returns 1 if successful and -1 if an irregular stop has occurred.

`int create_backward_pwm(int dist, int speed)`

Drives backward a certain distance at a set speed. Distance is in MM. Speed is from 0-255. Function returns 1 if successful and -1 if an irregular stop has occurred.
