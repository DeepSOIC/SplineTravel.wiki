![](https://github.com/DeepSOIC/SplineTravel-documentation/blob/master/Pictures/travelsettings-screenshot.png)
![](https://github.com/DeepSOIC/SplineTravel-documentation/blob/master/Pictures/Bezier-and-velocities.png)
# Spline travel generator
If "Spline travel" button is down, all travel moves are going to be replaced by smooth ones. The travel path is a 3rd-order Bezier curve, constructed so as to match exit and enter speeds, and not exceeding acceleration setting. 

The move as the Bezier curve is traced with time put as its parameter. This means that the speed is changing throughout the curve. If required, the speed is artificially limited to not exceed the speed limit setting (thus, speed limit does not affect the shape of the curve). 

## Speed limit
## Acceleration
## Curve tessellation (jerk)
## Z jerk (for hopping)