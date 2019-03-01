Database using floats instead of varchar: expinfo.py - creates a table with info about the experience. 

Using robotstate.py a locomotion experience was recorded to the database. *!*

**getdatafdb.py and anglemoveto.py:**

 - reads data from database*!* (robot joint angles previously recorded with the robot NAO).

 - sends data to robot joint ( only using legs joints ) and reads the current angle position in real-time. Works fine on the simulator but not on the real robot.  

 - calculates the error between the desired joint position and the real joint position achieved and moves on the next iteration when the error is smaller than e.g. "1%" 

 - naoqi API functionalities analysis. 
 