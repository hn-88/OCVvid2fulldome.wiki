Example use cases include scenes like this one, from the planetarium show [Cosmic Colors](https://glpa.org/cosmic-colors-kit) -
![Cosmic Colors screenshot](https://github.com/hn-88/OCVWarpWikiImages/raw/master/Screenshot%20from%202020-05-15%2013-46-58.jpg)

Such an effect can usually be created with Adobe After Effects or something similar, using tools like DomeXF Dome master plugin.

Using OCVvid2fulldome and a haphazard collection of video files, without arranging them properly in an aesthetic manner, I got this screenshot, where 10 videos (with some duplicates) are projected at different angles and sizes.

![OCVvid2fulldome screenshot](https://github.com/hn-88/OCVWarpWikiImages/raw/master/Screenshot%20from%20output10.avi.jpg)

The ini file related to the above is [here](https://github.com/hn-88/OCVWarpWikiImages/blob/master/output10.ini).

With version 1.6, an ini file similar to the one above results in the image below. We see that the angle mapping has changed, with the direction of the angles specified in the ini file being mapped differently. This seems to be a difference in behaviour between Windows and Linux builds - need to verify if exactly the same code produces different behaviour for the executable on Windows and Linux. The screenshot above is from Linux, the screenshots below are from Windows.

![OCVvid2fulldome v1.6 screenshot on Windows](https://github.com/hn-88/OCVWarpWikiImages/raw/master/Screenshot%2520from%2520output10v1_6.avi.jpg)