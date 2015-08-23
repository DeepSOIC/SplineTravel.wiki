This is a how-to guide of how to use SplineTravel to print something.

### 0. Prerequisites
It is expected that you know, how to generate g-code for a model (hint: use a slicer program), and how to send g-code program to a printer.

To run SplineTravel, a PC running Windows is needed. SplineTravel may also run on Wine (if it actually does, or does not, please tell me!).

### 1. Download the executable from SplineTravel repository, [here](https://github.com/DeepSOIC/SplineTravel) (the executable is named SplineTravel.exe). Make sure it runs.

### 2. Slice your model.
When slicing, consider the following:

* Use relative E values (using absolute E values may work, but it is untested so far).

* If using Slic3r, make sure "Wipe while retracting" is off in printer/extruder settings

* As host program like Repetier-Host might be confused by SplineTravel's output, make sure you use right speed values (set them high ;) ). Changing feedrate in repetier-host is known to be not very compatible with SplineTravel.


