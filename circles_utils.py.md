#circles_utils.py

#File description
This file contains utility functions for the circles found in the images, such as drawing the circles in the images, calculating the areas and finding circles in the images using the given parameters for the HoughCircles function.

#Functions
##`get_radius_list(circles_dict)`
###Description
gets the radius of the found circle for each image
###Arguments
* circles_dict: dictionary where the keys are the name of the image and the values

##`draw_circles(circles, src_path, dest_folder)`
###Description
draws the given circles on the images
###Arguments
* circles: 		dictionary with the name of the images as keys and the circle
* parameters as values
* src_path:     path to the folder where the images original images are
* dest_folder:	path to the folder where the images will be saved

##`generate_circles(sol, src_path, image_names, min_rad, max_rad)`
###Description
Generates circles for each image using the given parameter for the HoughCircles algorithm
###Arguments
* sol:	list with the dp, minDist, param1 and param2 for the HoughCircles algorithm
* src_path:		path to the folder where the images are saved
* image_names: 	list with the names of the images
* min_rad: 		minimum circle radius for the HoughCircles algorithm
* max_rad: 		maximum circle radius for the HoughCircles algorithm

##`count_pixels(img, circle)`
###Description
Counts the percentage of black pixels and white pixels inside the given circle
###Arguments
* circle: 	list with a circle's parameters (x,y,radius)
* img:		2-dimensional matrix (image)

##`select_circle(img, circles)`
###Description
Selects the best circle in the given image
###Arguments
* img: 		a binarized image
* circles: 	list of circles

##`select_circles(threshold,dict_circles, src_path)`
###Description
Selects the best circles in each image
###Arguments
* threshold: 		a binarized image
* dict_circles: 	dictionary where the keys are the image names and the values are a list of circles
* src_path:		path to the folder where the images are saved

##`get_baseline_area(list_areas, n_images)`
###Description
calculates the baseline area
###Arguments
* list_areas: 		list with the areas of the circles
* n_images:   number of images that will be used to calculate the baseline area

##`get_percentage_area(list_areas, baseline_area)`
###Description
calculates the percentage of pupil area for each image
###Arguments
* list_areas: 		list with the areas of the circles
* baseline_area: 	the baseline area

##`get_areas(list_radius)`
###Description
calculates the pupil area for each image
###Arguments
* list_radius: list with the radius of the circles