#videoProcessor.py

#Description
This file contains the function that makes the sampling on the videos.

#Functions

##`run_sampling(dest_folder, video_path, cap_rate)`
###Description
makes the video sampling, saving one frame every given amount of time determined by the cap_rate parameter.
###Arguments
* dest_folder:  path to the folder where the images will be saved
* video_path:   path to the video file
* cap_rate:     The frame capturing rate: the code captures 1 frame every CAP_RATE seconds.

