## Build move
Build move is a G1 command with positive extrusion. Build moves are the moves that actually build stuff.

## E
E stands for "extruder coordinate". In G-code commands, extrusion value argument is prefixed by "E".

## Jerk
Jerk is used here in a jargonized, 3d-printerist way. Jerk is referring to a change in speed (vector) between adjacent G commands. Usually, if jerk exceeds a threshold set in printer firmware, the printer will apply decelerate-accelerate sequence to the move joint. Whenever the word jerk appears in SplineTravel settings, it is a good idea to keep that setting below corresponding jerk threshold in firmware.

Note that a scientific meaning of the word "jerk" is different: it is a rate of change of acceleration.

## Retraction
Retraction is reversing the extruder to relieve the pressure in it, to limit the amount of plastic oozing from it while traveling.

## Seam
Seam is the point where a loop of extrusion starts and ends. It is usually very apparent on a 3d-printed model if it lies on a smooth surface; it is typical for seams to increase with increasing print speed.

## Spline
Spline is a piecewise curve with a certain degree of parametric continuity at joints. SplineTravel's aim is to make the whole print process a spline with velocity being a continuous function of time.

## Travel move, Travel
Traveling is the process of getting extruder into position to begin another [build move](#build-move).

Travel move can be either:

a) a G1 command with no E argument

b) a sequence of move commands between two build moves, including retraction and unretraction.

## Z-hopping
Z-hopping is a technique of raising the extruder above the model while printing, to prevent it from wiping the model, depositing ooze all over the place.