#Dependencies
* [OpenCV3](http://docs.opencv.org/3.0-beta/doc/py_tutorials/py_setup/py_intro/py_intro.html)
* [Matplotlib](http://matplotlib.org/)
* [Numpy](http://www.numpy.org/)   
* [PyQt4](https://riverbankcomputing.com/software/pyqt/intro)
* [QtDesigner](http://doc.qt.io/qt-4.8/designer-manual.html)

#Files and functions
On the following links you can find the the purpose of each file and the documentation for each of their functions.  
  
[circles_utils.py](https://github.com/tallesventura/pupil-size-detection/wiki/circles_utils.py)  
[graph_builder.py](https://github.com/tallesventura/pupil-size-detection/wiki/graph_builder.py)  
[parameter_selector.py](https://github.com/tallesventura/pupil-size-detection/wiki/parameter_selector.py)  
[preProcessing.py](https://github.com/tallesventura/pupil-size-detection/wiki/preProcessing.py)  
[videoProcessor.py](https://github.com/tallesventura/pupil-size-detection/wiki/videoProcessor.py) 

#To do list
* Finish the GUI for plotting the graph
* Fully automate the pupil detection
* Change the `graph_builder.py` file so that it works with an arbitrary amount of different video samples instead of only working for 4 at a time.
* Fix bugs with the GUI codes.
* Find a better meta-heuristic for parameter selection for the HoughCircles algorithm.