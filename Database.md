Mysql Database : (itshoedata) this database has 3 tables, 1 to store the sensors information, 1 to store the gait parameters (frequency, maxstepX, stepheight, ..) and 1 table to store the robot internal state (joint values). (More variables, such as the robot sensors data can also be included to this table).

1- "sensordata.py" ROS node to subscribe the instrumented shoe sensors data and store it on the database. Additionally, stores the gait information in a different table.

2- "robotstate.py" subscribe and store the robot joint data on the database. The idea here is to record all the joint positions for a specific locomotion task.

3- "moveto.py" communicate with the robot and request the joint data during a moveto action.

table structures:

(itshoedata) : | IP | DATE | n reads | s1 to s8 | other (info about the experience) |

(gaitpar)    : | DATE | distance | maxstepx | maxstepy | maxsteptheta | maxstepfrequency | stepheight | other |

(robotjoint) : |DATE | 26 JOINTS | other |


Problems- not using the correct variable type (e.g. FLOAT for the joint position instead of VARCHAR )
        - it is required more time than the experience time to store all the data
