![](https://github.com/DeepSOIC/SplineTravel-documentation/blob/master/Pictures/travelsettings-screenshot.png)
## Retract
Sets the length of retraction. This is either the length of raw filament in mm, or may be the volume (or whatever units are active in the G-code file being processed; SplineTravel is not aware if that yet).

Retracting is going to be generated for all travel moves in the file, except for the very first one and the very last one. Retraction commands issued by the slicer will be overridden.

## Spline travel
If this button is down, travel moves are going to be replaced with smooth Bezier curves, constructed in order to match the exit speed of previous build move and enter speed of the next build move.

## Straight travel
Conventional travel commands. Note that even in this mode, slicer's travel commands will still be replaced with new ones. 