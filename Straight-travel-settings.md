![](https://github.com/DeepSOIC/SplineTravel-documentation/blob/master/Pictures/travelsettings-screenshot.png)
# Straight travel generator
Straight travel is basically what all slicers generate. For various reasons, SplineTravel has to re-generate all travel moves, so slicer's settings regarding travel trajectory and retraction are not going to make it through SplineTravel in any case.

Straight travel generates the following sequence of commands:

1. (optional) Retract.

2. (optional) Raise Z

3. Travel to new location

4. (optional) Lower Z

5. (optional) Unretract

Z commands are generated whenever Z-hop value is nonzero. Retract/Unretract commands are generated if "retract" setting is nonzero, and may be suppressed if seam concealment is on, and retract/unretract are integrated into build moves.

## Speed
Sets the speed of travel, in mm/s.

## Z-hop
Sets the height of Z-hopping (raising Z before traveling, to prevent ooze from scattering all over the model because of extruder touching the model). Raising and lowering of Z value is currently (as of rev. 73) done with the speed equal to the speed of travel (needs extra parameter, it is a todo).

## Retract speed
Self-explanatory. Note that it doesn't affect the speeds of seam concealment retraction and spline travel retraction, those are controlled by their own settings.
