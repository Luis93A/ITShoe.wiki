Using the NAOQI API it is possible to make the robot walk while making some adjusts that can improve the robot gait performance on different floors 

**Joint control: **

**1 - angleInterpolation/angleInterpolation with speed (Blocking Call): ** Interpolates one or multiple joints to a target angle or along timed trajectories. Inputs(4): Joint name/s, angleList/s, timeList/s, absolute or relative angles

or

**2 - setAngles/changeAngles (Non-Blocking Call):** sets joint angles. Inputs(3): Joint name/s, angle/s, fraction of maximum speed

and 

**3 - getAngles:** get the joint angles "real-time"

**Locomotion control:**


**1 - move/setWalkTargetVelocity  (Non-Blocking Call):** makes the robot move at the given velocity with a move configuration. Since this is a non-blocking call it is possible to "interrupt" and change one or both foot gait configuration. Additionally it is also possible to control the robot head and arms while moving.
The parameters of the gait that are user-settable are: Max step X; Max step Y; max rotation around Z; Max step frequency (0-1 normalized; Step height; TorsoWx (torso rotation aroud X); TorsoWy. 

**2- walkto (Blocking-Call): ** Same as previous but nothing can be done until the walk action is done, since this is a blocking call. 

**3 - moveIsActive:** Allow the user to do "N" instructions while the robot is moving. 

**Cartesian Control:**

**1- setPosition/positionInterpolations (Blocking-Call):** Allow to choose a frame (world, robot or torso frame) and move the effector/s of the robot in a cartesian space (x,y,z,wx,wy,wz). This function also requires the time that corresponds to each effector path.

