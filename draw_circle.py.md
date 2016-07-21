#draw_circle.py

#Description
In this class we use OpenCV mouse event handler to show and given image and the user can draw a circle on it. The main goal of this class is get user input to improve the pupil size detection algorithm answer.

#Functions
##`draw_circle(self, event, x, y, flags, param)`
###Description
Define the actions for mouse button events used to draw a circle. This function defines that a circle is drawn when the mouse is moving using left click

##`show(self, path)`
###Description
Given the path to an image, it opens that image in a OpenCV window and the user can draw on it. There are two shortcut that are used
* S - pressing 's' the user saves the work done
* Q - pressing 'q' the user quits the window without save. 


