![](https://github.com/DeepSOIC/SplineTravel-documentation/blob/master/Pictures/travelsettings-screenshot.png)
## Retract
Sets the length of retraction. This is either the length of raw filament in mm, or may be the volume (or whatever units are active in the G-code file being processed; SplineTravel is not aware if that yet).

Retracting is going to be generated for all travel moves in the file, except for the very first one and the very last one. Retraction commands issued by the slicer will be overridden.
