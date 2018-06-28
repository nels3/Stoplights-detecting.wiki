## On this page you can see the description of algorithm that detects stop lights and changing their colours.

edit. To do: New version with ROI at first (where we think the stop lights could be). 
 
### Idea:
0. Getting frame and making ROI where we think the stop lights could be.
1. Searching for the biggest black contour in the picture (first splitting to black).
2. Creating from this contour rectangle and making new ROI on new frames.
3. We filter next frames in red colour on ROI. 
4. Preparing image: blurring. 
5. Applying HoughCircle.
6. When we find good red circle we memorize the parameters (where it is and his radius). 
7. Creating rectange based on the red circle that include the area where green light should be. 
8. Making new ROI on next frames and we filter in green colour. 
9a. Checking when there will be big change in amount of green pixels. 
9b. Checking when HoughCircle will find a circle in this ROI.

Code is in trafficlight_second.cpp.
In files: trafficlight_odroid.cpp and light_odroid.cpp is code that is tested on odroid. It is in development phase. 
The whole algorithm is in testing phase. 

### Comments:
ad -1 We have RED-GREEN lights not RED-YELLOW-GREEN lights.

ad 1/2 Works fine when there is checking if the rectangle is stable.

ad 3 When splitting we are giving the range of red colour. It is taken into account that there is brightness and darkness of red colour. 

ad 4 We are blurring using function GaussianBlur.

ad 5 HoughCircle algoritm has a lot of interesting parameters, that can optimize its work. I will test more the parameters like param1, param2, maxradius, minradius. 

-> Param1 tells us how close circles can be.It his parameter is big we will avoid the situation when one circle shows like more circles. 

-> Param2 tells us how fake circle can be. This means that the smaller this parameter is the biggest deviation from ideal circle there is. In our case there could be ellipse or we can have partial covering of the ellipse by the "peak" of the stop lighs, that's why this parameter is so important. We change his value, when there is no circle (and we know there is one).

-> maxradius (and minradius) tells us how the radius can be. If we give the the limits this algorithm works faster. The Default minimal is 1 and maximum is the biggest dimension of frame. 

ad 6 Currently we are checking if we have one good circle. We are searching for it only in area of stop light. Parameters are choose by trials and errors. There should be more test. Sometimes works better when we are using black colour and there are looking for the circle (the circle look better in some cases).

ad 7 The Rectangle that creates the ROI we are implementing as being little bit lower than red circle. The dimensions are closely connected to red circle parameters.  

ad 8 We are checking only small area of frame, what is good. (If we are sure that everything was alright before). 

ad 9a We are checking if there is big change in the amount of green pixels in the frame. The area is small. (Function countNonZero)

ad 9b We can check if there is green circle using HoughCircle. I am still testing what is better. 

## To do:
Tests with bigger number of photos (situations).

Testing with camera.

Maybe it is better to use RGB format rather than HSV.

Refined searching for red light. Sometimes it is better to look for black colour (not red) and there searching for circles. 

### Hopes:
A lot of places where code can be developed.

### Disadvantages:
Test if the algorithm doesn't get any stupid things from frame. It is possible with Hough Circle, especially when we are manipulating with parameters. 

## Examples:

### First testing photo

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/2.jpg)

Input frame.

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/1.jpg)

Image with black contour and the rectangle from this area.

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/3.jpg)

ROI where the stop lights are. We are searching there for red circle.

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/4.jpg)

Images shows the preparation of searching for red circle. 

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/5.jpg)

ROI with the area where we look for green light. In the upper photo there isn't green light and in the down photo there is green light.

### Second testing photo

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/6.jpg)

Input frame.

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/7.jpg)

Image with black contour and the rectangle from this area.

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/8.jpg)

ROI where the stop lights are. We are searching there for red circle.

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/9.jpg)

Images shows the preparation of searching for red circle. 

![](https://github.com/nels3/Stoplights-detecting/blob/master/image/10.jpg)

ROI with the area where we look for green light. In the upper photo there isn't green light and in the down photo there is green light.
