* OCVvid2fulldome takes "normal" or "flat" videos as input, and outputs a video with 180-degree fisheye distortion, like a video made from "fulldome masters". Please see the [Examples](https://github.com/hn-88/OCVvid2fulldome/wiki/Examples) page for sample use case.
* OCVvid2fulldome **MUST** be run from a terminal, or command prompt in Windows.
* When run for the first time, OCVvid2fulldome asks you to input various parameters like output video width, (which is equal to output video height, since fulldome masters are square in shape).
* When asked, output filename and path must be specified with extension, like ```filename.mp4``` or ```my file name.avi``` or ```anothername.mkv```.
* Typical output is shown below. If a large number of input videos are chosen and the output video width is large, OCVvid2fulldome will take a few seconds to calculate the internal remap files. This will be shown on the command-line as ```Vid1 x:90 y:20``` etc.
```
ini file not supplied or unreadable. So, manual inputs ...
Enter Output video width (=height): 1024
Enter Output video framerate (fps): 20
Enter Output video fourcc (default is XVID): 
Enter number of videos (max=99): 2
Enter desired position for this video as degrees longitude, back = 0: 180
Enter desired height for this video as degrees latitude, horizon = 0: 30
Enter desired width for this video in degrees: 60
Enter desired position for this video as degrees longitude, back = 0: 90
Enter desired height for this video as degrees latitude, horizon = 0: 20
Enter desired width for this video in degrees: 60
Vid1 x:90 y:20Output codec type: XVID
Frame: 250  fps: 15.0           
Finished writing.
```
* OCVvid2fulldome will save the entered parameters as an ini file in the same directory as the output video file, with the same name with .ini at the end.
* If a previously created ini file is available, that can be passed to the executable as the first command-line argument, like ```./OCVvid2fulldome ~/Downloads/outputW2Earth720.ini```. In this case, you don't need to manually input all the parameters again. Please note that paths with spaces in them must be enclosed within quotes. On Windows, this might be something like ```OCVvid2fulldomeWin32.exe "C:/Downloads/a path with spaces/outputW2Earth720.ini"``` or ```OCVvid2fulldomeWin32.exe "C:\\Downloads\\a path with spaces\\outputW2Earth720.ini"``` - that is, if ```\``` backslashes are used, they may need to be repeated twice. 
* The following keyboard commands can be used while OCVvid2fulldome is running - 
```
ESC, x or X to exit
u, + or =   to increase latitude of all videos by 1 degree - the angle seen vertically in output
m, - or _   to decrease latitude by 1 degree 
U           to increase latitude by 10 degrees
M           to decrease latitude by 10 degrees
k, ] or }   to increase longitude of all videos by 1 degree - the angle seen horizontally in output
h, [ or {   to decrease longitude by 1 degree - the angle seen horizontally in output
K           to increase longitude by 10 degrees
H           to decrease longitude by 10 degrees
d or D      to toggle display of warped file. Turning off display marginally increases processing speed.
```