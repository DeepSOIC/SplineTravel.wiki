![](https://github.com/DeepSOIC/SplineTravel-documentation/blob/master/Pictures/seamconcealment-screenshot.png)

# How it works
SplineTravel's seam concealment (or seam blending) is a technique for spreading out the seam (the place where perimeter loop ends meet). This is done by doing retraction and unretraction while tracing the loop.

(picture)

Seam concealment involves the following steps:

1. Remove unretraction from the travel move preceding the perimeter. 

2. Instead of starting to extrude the perimeter as usual, start tracing the perimeter and unretract.

3. As unretract is complete, extrude the full the perimeter.

4. Continue tracing the loop while retracting.

5. When the required retract amount is reached, start the travel move (with retraction withdrawn from the move). 

So, the perimeter loop is overdone, and if the loop is small, or retract speed is low, or print speed is high, the perimeter may be looped two and more times in a row.

