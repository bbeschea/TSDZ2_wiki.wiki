# Torque sensor hardware calibration
The harware calibration offers better motor power and responsiveness. This is obtained by getting a much better torque sensor range.

This is **tested on 0.20.0**, but it can work also on other versions. I will use **(!)** sign for important tips or problems that might occur.

In this tutorial has the following steps:
1. Torque sensor removal
1. Adjustment and validation
1. Putting everything back

For this operation you will need the following tools:
- pliers for O-ring
- philips screwdriver
- 5mm star screwdriver for torque sensor
- one big hammer (1 kg) wrapped in rubber (I use a bike tube)

## 1. Torque sensor removal
First it is needed to remove the central axel. In order to do this you need to remove first the small O-ring and after to push it from right motor side to the left. You can use the hammer in rubber but hit it very lightly. I recomand that also the big gear is removed although is it not mandatory. It will help with the assambly procedure. For this is needed to remove the big O-ring atatched to the torque sensor and then remove the gear.

![Frontal motor with O-rings](https://github.com/bbeschea/TSDZ2_wiki/blob/master/TorqueCalibration/IMG_20200924_163009.jpg)

* **(!)** It is important you do not bend the axle edges, or it will not enter easy back and needs to be adjusted. This is why I used a heavy hammer with big impact. The number of hits has to be as small as possible. Use the hammer weight not the arm stength since the hits need to be precise.

![Axel removed](https://github.com/bbeschea/TSDZ2_wiki/blob/master/TorqueCalibration/IMG_20200924_164552.jpg)

After the operation the axle should be visible like in the picture above and you are able to pull it out.

Next is the most delicate part where you take out the sensor.

![Sensor removal](https://github.com/bbeschea/TSDZ2_wiki/blob/master/TorqueCalibration/IMG_20200924_165138.jpg)

* First remove the torque sensor connector from the controller (2 wires red and black). 
* After this I use the axle backwords to push the sensor out. It is needed to fit the cog profile from the axle with the one on the torque sensor. While pushing it with your hand rotate until the axle gets in the profile and you can not rotate it. See picture above.
* Use a plastic bag on the right side of the motor where the torque sensor will go out. **(!)** You need to make sure you do not loose the 3 little springs!
* Now hit with the hammer firmly the other axle head until the sensor gets out. **(!)** Make sure the hammer is in rubber so you DO NOT bend the axle head edges or you will have a hard time putting it back.

![Sensor removal](https://github.com/bbeschea/TSDZ2_wiki/blob/master/TorqueCalibration/IMG_20200924_165150.jpg)

The result is shown below.

![Sensor removal](https://github.com/bbeschea/TSDZ2_wiki/blob/master/TorqueCalibration/IMG_20200924_171306.jpg)

## 2. Adjustment and validation

Connect the torque sensor to the controller and start the motor as below.

![Calibration](https://github.com/bbeschea/TSDZ2_wiki/blob/master/TorqueCalibration/IMG_20200924_172711.jpg)

Go to the menu that shows the torque value idle, in my case 11-2. It now shows 196 and the maximum value obtained with 80kg on one pedal is 256. So a torque range of 60 units.

![Calibration](https://github.com/bbeschea/TSDZ2_wiki/blob/master/TorqueCalibration/IMG_20200924_172723.jpg)

Now use the star screwdriver to loosen the to screws on the torque sensor and move it with the finger to the left until value is as small as possbile. (check screen) The value differs from sensor to sensor. Now tighten back the screws and press with the finger on the central black piece from left to right. You should get a variation of 10-20 units depending how strong you push.

![Calibration](https://github.com/bbeschea/TSDZ2_wiki/blob/master/TorqueCalibration/IMG_20200924_172749.jpg)

* **(!)** Do not use any tools. If done properly it should work with just your thumb.
* **(!)** If you see no variation, you moved the central black piece to much to the left and the 2 small magnets above it are not longer detected. So you need to unscrew the central piece and move it a bit to the right. Repeat the procedure until you find the minimal idle value that feels the thumb press. 

![Calibration](https://github.com/bbeschea/TSDZ2_wiki/blob/master/TorqueCalibration/IMG_20200924_182338.jpg)

In the end I managed to obtain on this torque sensor 68. So the new torque sensor sensibility is 256-68=188 from 60. Not bad at all!

## 3. Putting everything back
**(!)** Before starting you should glue the springs to the motor case. This way you do not have to worry about springs moving while you put the sensor back. Also use some grease on the case so the sensor gets in easier.

![Glue](https://github.com/bbeschea/TSDZ2_wiki/blob/master/TorqueCalibration/IMG_20200924_172042.jpg)

Put the torque sensor ring on the springs and connect it to the controller.

![Sensor](https://github.com/bbeschea/TSDZ2_wiki/blob/master/TorqueCalibration/IMG_20200924_182903.jpg)

Put the other torque sensor part on it making sure it is the disk is paralel to the case.

![Gear](https://github.com/bbeschea/TSDZ2_wiki/blob/master/TorqueCalibration/IMG_20200924_182924.jpg)

Now use the hammer to insert the torque sensor into the case. Hit the central flat part of the torque sensor until it is in place. Do not hit it too hard. It shoud go in from 3-4 firm strikes. Make sure the big gear is on same level with the small one and is a bit below it. 

Insert the axle from right to left matching the torque sensor inner profile. At final position, you should see the marker for the small O-ring comming out of the torque sensor so you are able to put it on to the axle. You can use the hammer to get it in final position but be gentle!

![final](https://github.com/bbeschea/TSDZ2_wiki/blob/master/TorqueCalibration/IMG_20200924_183947.jpg)

**(!)** if the axle does not go smooth when pressing it from left to right, it means the axle edges are bend by the hammer stikes and you need to adjust it with abrasive disk. Check it carefully before making any adjustments.

![final](https://github.com/bbeschea/TSDZ2_wiki/blob/master/TorqueCalibration/IMG_20200924_183956.jpg)

At the end put the gasket back on the left side.

Assembly is now comlete. Hope this helps!

Now enjoy a fully calibrated torque sensor! :)