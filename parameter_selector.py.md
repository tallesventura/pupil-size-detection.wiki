#parameter_selector.py

#Description
This file contains the implementation of the [ILS (Iterated Local Search)](https://en.wikipedia.org/wiki/Iterated_local_search) meta-heuristic to find parameters for the OpenCV HoughCircles function. We want to minimize the cost function given by: 
![](http://api.gmath.guru/cgi-bin/gmath?C%3DPN_b%5Ccdot%20PC_b%2BPN_w%5Ccdot%20PC_w)
where:
* ![](http://api.gmath.guru/cgi-bin/gmath?C) is the cost
* ![](http://api.gmath.guru/cgi-bin/gmath?PN_b) is the penalty for black pixels
* ![](http://api.gmath.guru/cgi-bin/gmath?PC_b) is the percentage of black pixels in the circle
* ![](http://api.gmath.guru/cgi-bin/gmath?PN_w) is the penalty for white pixels
* ![](http://api.gmath.guru/cgi-bin/gmath?PC_w) is the percentage of white pixels in the circle

For the ILS function, an initial solution is needed. It is from that initial solution that the algorithm will look for better solutions.

#Functions

##`calc_cost(black, white)`
###Description
calculates the cost of the objective function
###Arguments
* black: percentage of black pixels
* white: percentage of white pixels


##`local_search(img_gray_scale,img_bin,sol,cost,min_rad,max_rad)`
###Description
applies a local search on the neighborhood of the given solution
###Arguments
* img_bin: 	image with a threshold applied
* sol: 		initial solution
* cost: 	initial cost
* min_rad: 	minimum radius
* max_rad: 	maximum radius


##`ils(img_gray_scale,img_bin,sol,min_rad,max_rad)`
###Description
Implementation of the Iterated Local Search Meta-Heuristic
###Arguments
* img_bin: 	image with a threshold applied
* sol: 		initial solution
* min_rad: 	minimum radius
* max_rad: 	maximum radius