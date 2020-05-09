* Take "flat" videos as inputs from user
* For each "flat" video, user specifies latitude and longitude of view angle, and width
* From the view angle, the "flat" video is mapped onto a sphere with one of the mappings at [http://paulbourke.net/dome/fisheye/](http://paulbourke.net/dome/fisheye/)
* From the width, height is calculated to maintain aspect ratio
* Once all the calculations are done, the remap function is used to speed up processing, without the need to recalculate mappings for each frame as in Blender etc.
