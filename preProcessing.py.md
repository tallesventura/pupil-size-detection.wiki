#preProcessing.py

#Description
This file contains the functions used to pre process the image before the HoughCircles algorithm is applied on them.

#Functions

##`createClare(img)`
###Description
Applies equalization to the image
###Arguments
* img:	2-dimensional matrix (image)

##`erosion(image)`
###Description
Applies erosion to the image
###Arguments
* image:     2-dimensional matrix (image)

##`cut_eye_pos(in_img)`
###Description
Crops the eye part of the image
###Arguments
* in_img:	2-dimensional matrix (image)

##`run(image_names, src_path, gray_path, binarized_path)`
###Description
his function reads the original images, applies some processing and generates two new images for each original image in result: one grayscale image and one binarized image (threshold applied)
###Arguments
* image_names:		list with the name of the images
* src_path:		the path to the folder where the original images are saved
* gray_path:		the path to the folder where the gray_scale images will be saved
* binarizes_path:	path to the folder where the images with the threshold applied will be saved