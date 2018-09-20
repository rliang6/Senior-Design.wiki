System Performance:

In the current system we could not find a way to detect the signal as a car but we could get a signal to pop up. So we had to get the user to use their own eyes to observe minimum and maximum cars that are passing by. After that the user inputs the information the software will then use Gaussian filtering to determine the amount of cars passing through. So human eyes depending on one's reaction are usually pretty accurate so generally there are not many false negatives for short few second videos. However if the video was an entire minute long then it would be harder for the user to approximate the values of the cars because there are so many fluctuations in the amount of cars passing by it would be hard to define an actual min and max.

What ways are there to improve:

One way that the system could be improved is that the code could could have included two lines to show a range that the cars pass through. Even though the software behind the system can detect whether there is something passing by with the use of of a high pass filter it cannot recognise that the specific "signal" is a car. One way to improve it is have code that recognises that the signal passed through the two lines and if a signal passes through that region then there is a car.

Another more accurate way to improve this code is with the use of machine learning which will "learn" the shape of a car and if the shape of the signal matches up with the shape of a car then the counter increments by one. Of course that is something that has not been taught to us yet so that will be a difficult way to implement the software algorithm.

There is also a slight problem with the previously mentioned methods where there is a logic counter clock that will count the amount of cars so each pulse will represent about one second so that each time a car passes the computer assumes it takes one second to pass by so that it increments the counter one by one for each car. However if there is a traffic jam and a car takes 10 seconds to pass through that specific range then the counter can count ten cars instead of 1. So one way to fix that is to count the amount of pulses in the logic clock.

Choice of Libraries:

There were multiple major libraries used for this assignment which included imageio and numpy as the main ones. Firstly, the reason for choosing numpy was because it could perform faster operations than doing for loops for each data structure which is much more efficiently. To add on the imageio library is designed for reading and writing to image files which is also much more efficient then finding a way to do it via other more tedious methods. Lastly the scipy library was used for its Gaussian filter, which we used to process the video frames. Basically, if one wants to code efficiently without having to waste time on redundant code there are libraries with functions to help with that. It's a matter of doing research to see whether certain libraries exist to take care of tedious tasks that can be done easily with a function.

Summary of Algorithm:

After a video file is recorded by the pi, the user then runs analyzer.py. Through analyzer.pi the video is first converted into gray scale by calling convert2gray.py. Once the file is converted to gray scale the video is processed with a Gaussian low pass filter. By doing so, we can detect the edges of the objects in the image. One frame of the video after it had been processed is shown below in Figure 1. 

Figure 1: Frame of Video After Filter Processing
![](https://github.com/rliang6/Senior-Design/blob/master/test%20(1).png)

Next the sum of the pixel values for each frame of the video is taken and used to find a correlation between the amount of edges on the screen and number of cars. As seen in the figure above, there are 3 cars and they produce more "white" pixels increasing the value. The values increase since the background edges do not change much as they are static objects. 

The code prompts the user to enter the maximum and minimum amount of cars on the screen in the entire video to determine the correlation between the sum of pixels and the number of cars. A linear relationship was used as we assumed that the background edges vary by very small amounts in each frame, and so the only contributing factor to the changes in the sum of pixels is the changing number of cars. It then uses this correlation to approximate the number of cars in each frame. A graph of the results is included below. 

![](https://github.com/rliang6/Senior-Design/blob/master/plotofcarsovertime.png)
The gray scale version of the video analyzed for this plot is included in this repository, and the number of cars visible in the video and estimated by the code did not vary much. 

Sources:

The code for plotting the excel document was done with guidance by python documentation found on Google and Stack Overflow. The video recording code was also done with help from the raspberry pi website.

Stack Overflow was also used to help find a way to filter the video frames, to produce an image like Figure 1. 

https://imageio.readthedocs.io/en/stable/examples.html was used to understand the imageio library, and provided code for converting the video to gray scale. 