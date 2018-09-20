Summary of Algorithm:
After a video file is recorded by the pi, the user then runs analyzer.py. Through analyzer.pi the video is first converted into gray scale by calling convert2gray.py. Once the file is converted to gray scale the video is processed with a gaussian low pass filter. By doing so, we can detect the edges of the objects in the image. One frame of the video after it had been processed is shown below in Figure 1. 

Figure 1: Frame of Video After Filter Processing
![](https://github.com/rliang6/Senior-Design/blob/master/test%20(1).png)

Next the sum of the pixel values for each frame of the video is taken and used to find a correlation between the amount of edges on the screen and number of cars. As seen in the figure above, there are 3 cars and they produce more "white" pixels increasing the value. 

The code prompts the user to enter the maximum and minimum amount of cars on the screen in the entire video to determine the correlation between the sum of pixels and the number of cars. It then uses this correlation to approximate the number of cars in each frame. A graph of the results is included at the end of this report. 