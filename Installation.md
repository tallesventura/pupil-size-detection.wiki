#Installing the dependencies
In order to the application to run, your computer has to have the following packages installed:
* Anaconda Python 3.5 distribution
* OpenCV3 Python library

The Anaconda Python 3.5 distribution can be downloaded [here](https://www.continuum.io/downloads). Choose the version according to your Operating System.  
After you have installed Anaconda, you need to install the OpenCV3 package into your Anaconda environment. It has to be installed via command line. You can follow the steps bellow according to the operating system you are using.

##Windows
1 - Open a command prompt window, you can do that by either searching for `command prompt` on the search box or by pressing 'windows buttom + R'. When you do that a window with a text box will pop up. Type `cmd` on it and press Enter.

2 - Type ```conda install -c menpo opencv3=3.1.0``` and press Enter


##Mac
1 - Open a command line terminal window, you can do that by pressing 'command + space' and then searching for 'terminal'. Select the 'terminal' application.

2 - Type ```conda install -c menpo opencv3=3.1.0``` and press Enter

##Mac
1 - Copy the path to the folder where the source code of the app is stored.
2 - Open a command line terminal window, you can do that by pressing 'command + space' and then searching for 'terminal'. Select the 'terminal' application.  
3 - type `cd <“the path you copied goes here”>`, but you don’t keep the less than and greater than signs, only the quotations.  
4 - type `python PDMain.py`.  

##Linux
1 - Open the default terminal 

2 - Type ```conda install -c menpo opencv3=3.1.0``` and press Enter

#Downloading the app
After you have finished installing the dependencies you need to follow these steps:  
1 - access the project's source code GitHub repository [here](https://github.com/tallesventura/pupil-size-detection).  
2 - Click on ![](https://github.com/tallesventura/pupil-size-detection/blob/master/resources/download%20buttom.png) and then on `Download ZIP`.  
3 - Decompress the file you have just downloaded.  

#Running the app

##Windows
To run the app on Windows, press Ctrl + R, a new screen will pop up, into this new screen type 'cmd' and hit enter. the terminal will show up, now type 'cd "pathfortheproject"' on the terminal and hit enter. Finally, type 'python PDMain.py' and the application will start.

##Mac
1 - Copy the path to the folder where the source code of the app is stored.  
2 - Open a command line terminal window, you can do that by pressing 'command + space' and then searching for 'terminal'. Select the 'terminal' application.   
3 - type `cd <“the path you copied goes here”>`, but you don’t keep the less than and greater than signs, only the quotations.  
4 - type `python PDMain.py`. 

##Linux 
To run the app on Linux you can browse through your file system to be in project's folder. With a right click you can see the option `Open in Terminal`. After left click on this option a new terminal will pop up and you can just type:
`python PDMain.py` on it and the application will start.

