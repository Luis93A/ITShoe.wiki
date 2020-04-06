
**1 Itshoe dynamic repeatability**

1- build a support for the ITshoe to be added to a tensile testing machine;

![](https://github.com/Luis93A/ITShoe/blob/master/ITshoe/Untitled.jpg)

2- apply force multiple times and measure the sensors data;

3- plot charts and compare the data;

(On hold waiting for permission to go to the laboratory)


**2 Register more data and improve network performance**

**Problem:** Trained networks only correctly matches at best 80% of the testing data


2- filter steps; find and delete bad represented steps (some robot problems while gathering data led to some meaningless steps (e.g first 2 steps, last step, some steps measured while the robot had some (hardware) walking problems..);  

3- try new representation of steps (currently using the horizontal forces x,y + robot gyroscope x,y,z + accelerometer x,y,z and torso angle x,y,z [rad]); trying to mix all the sensors data to achieve the best combination that represents best the robot steps;

4- Although it detects some steps (live) it is still not enough so more data will be added to represent the same steps and the performance will be tested to see if it improves;

(5)- after a correct floor classification, the gait parameters will be adapted to reduce the error of the CoM, ZMP tracking and the inclination of the body;

**3 Write PT II**!!!

**4 Continue subjects work**!!!