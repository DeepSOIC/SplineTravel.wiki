This is a how-to guide of how to use SplineTravel to print something.

### 0. Prerequisites
It is expected that you know, how to generate g-code for a model (hint: use a slicer program), and how to send g-code program to a printer.

To run SplineTravel, a PC running Windows is needed. SplineTravel may also run on Wine (if it actually does, or does not, please tell me!).

### 1. Check SplineTravel runs
Download the executable from SplineTravel repository, [here](https://github.com/DeepSOIC/SplineTravel) (the executable is named SplineTravel.exe). Make sure it runs.

### 2. Slice your model.
When slicing, consider the following:

* Use relative E values (using absolute E values may work, but it is untested so far).

* If using Slic3r, make sure "Wipe while retracting" is off in printer/extruder settings

* As host program like Repetier-Host might be confused by SplineTravel's output, make sure you use right speed values (don't be shy, set them high ;) ). Changing feedrate in repetier-host is known to be not very compatible with SplineTravel.

* Travel speed, travel trajectory, retraction and Z-hopping will be overridden by SplineTravel, so it doesn't matter how you set these up.

* You need to write slicer's output g-code into a text file. Line endings should be Windows (CR+LF) (needs a fix).

### 3. Process G-code in SplineTravel
In SplineTravel, put the slicer's output g-code file path into "input", and fill in output field (I recommend you don't overwrite the original, although you can). For example, append "st" to the file name.

Adjust the settings of SplineTravel (manual is to be written later), and hit the Go button. Wait till it finishes (may take a few minutes).

Load the resulting g-code file into print host program (or write it to SD card).

### 4. Dry run
Make sure your printer digests SplineTravel's output by running a dry run. It is very likely it won't at first try. If the speed of moves is irregular, make sure you have proper jerk/tessellation settings, or lower acceleration values, or disable retracts, Z-hopping, enable seam concealment.

### 5. Print
Fingers crossed, it will go smoothly =)
