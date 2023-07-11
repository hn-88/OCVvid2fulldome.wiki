* Take "flat" videos as inputs from user
* For each "flat" video, user specifies latitude and longitude of view angle, and width
* From the view angle, the "flat" video is mapped onto a sphere with one of the mappings at [http://paulbourke.net/dome/fisheye/](http://paulbourke.net/dome/fisheye/)
* From the width, height is calculated to maintain aspect ratio
* Once all the calculations are done, the remap function is used to speed up processing, without the need to recalculate mappings for each frame as in Blender etc.

### Version 1.0
I'll approximate the mapping by just setting the flat video centred on a blank Equirectangular 360 canvas. As long as the video is not too large, that is, it doesn't extend too far in latitude, mapping the equi360 to a 180 degree fisheye can easily be done using the techniques in [OCVWarp](https://github.com/hn-88/OCVWarp). Once the fisheye image is ready, it can be rotated to any part of the screen to match the desired view angle.

### Version 1.5
Instead of the two-stage mapping as in Version 1.0, I'll try to directly map each video to latitude and longitude, as in the image below, where a 4x3 aspect ratio image is being mapped onto the dome, with its centre at a height of 15 degrees, width of 40 degrees and height of 30 degrees.

![Mapping example 8x3](https://github.com/hn-88/OCVWarpWikiImages/raw/master/4x3.jpg)

### Version 1.6
This uses something similar to 1.0, but less buggy.

### Version 2.0
With this version, I will attempt to more accurately map the flat video onto the hemisphere so that a viewer at the centre of the dome accurately sees the flat video's projection at the desired latitude and longitude.