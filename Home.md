Welcome to the air-hockey wiki!

Init vision
1. Check field marks
    * Marks missing - fail
2. Check the robot
    * Robot missing - fail
3. Check the puck
    * Puck missing- fail 

Init controller (arduino)
1. Arduino waiting for init command with the current position
    * Error if the position is out of Range (TBD)
2. Arduino sends ACK back
On any error - cancel init. Show init error state


Init robot:
1. Move to START.
2. Perform test run. Move following field perimeter
Any error - cancel init. Show robot init error state

Ready? Start following puck