#Introduction
This project aims to automate part of the process of pupil detection and pupil area measurement that is used for detecting some diseases such as alzheimer and the use of cocaine.
For each patient, the input is a set of videos with different combinations of light intensity and frequency each. For each video, one frame is captured and saved every x seconds and then the baseline area is calculated using the first x samples of the video. For each image, the percentage of baseline area is calculated using the found baseline area. The output is a graph of percentage of baseline area vs time containing all the different light exposures ([see here](http://imgur.com/MgOZ2qr)).


The different steps of the process are usually done using a set of different tools. Some of then are very time consuming and require a lot of human assistance. This project aims to centralize the steps in one app and automate most of the steps in order to decrease the time needed to complete the process as well as simplifying it.


#How to use it?
This is a simplified flowchart of what the app does:
![simplified_flowchart](https://github.com/tallesventura/pupil-size-detection/blob/master/resources/simplified%20flowchart.png)
  
Before we explain how to use the app we have to take a look on it's screens:  
* Home screen


![](https://github.com/tallesventura/pupil-size-detection/blob/master/resources/MainWindow.png)


* Pupil detection screen



![](https://github.com/tallesventura/pupil-size-detection/blob/master/resources/SecondWindow.png)
  
##Uploading the video
1 - On the home screen click on `Upload`.  
2 - Find the video and select it.  

##Detecting the pupil
1 - After you have uploaded the video, the pupil detection window will be opened.  
2 - Follow the flowchart below. The explanation on how to perform the individual steps is located right below the chart.    
  
![](https://github.com/tallesventura/pupil-size-detection/blob/master/resources/pupil%20detection%20chart.png)  

* To run the detection algorithm you need to click on `Run detection`.  
* To indicate the pupil area you need to select the image on the list in the right hand side of the screen and click on `Edit image`.  
* To delete an image you need to select the image on the list in the right hand side of the screen and click on `Delete image`.  
* To save the detections you need to click on `Save`.  
    
Here's how a good and a bad detection look like 
  
  
![](https://github.com/tallesventura/pupil-size-detection/blob/master/resources/pupil%20detections.jpg)


##Plotting the graph
The graph plotting user interface is not finished yet.
