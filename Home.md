Welcome to the Botball LACT Libraries wiki!

These are the team-maintained libraries for working with the Botball-approved iRobot Create and KIPR Link devices. These are maintained by the Los Altos Botball team and may not be used by any other team.

The library is structured like so:

File Name Prefix[^1]  | Purpose in Library
------------- | -------------
`createDrive`  | Driving, movement, and distance related functions for controlling the iRobot Create 2.0.
`drive`  | Driving, movement, distance, and measurement related functions for using motors with the KIPR Link.
`generic` | Helper functions used by both libraries which are also convenient for programming either controller.
`singing` | Helper functions for playing sounds with the iRobot Create 2.0.
`newmenu` | I have no idea.

[^1]: A file name prefix is the file name without it's extension. So, `createDrive` would apply to both `createDrive.h` and `createDrive.c`.