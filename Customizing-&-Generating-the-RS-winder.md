**NOTE:** *Only customize the RS winder if the pre-generated STL files do not fit your needs.*

Steps to customizing the RS winder:
1. Download and install [FreeCAD](https://freecadweb.org/downloads.php). It is an amazingly well made free and open-source software.
2. Download the RS mainspring winder [FreeCAD project file](https://github.com/vishnu350/rs-mainspring-winder/blob/main/rs-winder.FCStd) and open it.
3. Open up the parameter spreadsheet on the left pane by double clicking on it.
4. Go through the parameter descriptions, and then tune the values to match your needs. You will need a caliper to measure your mainspring/barrel/etc dimensions.
5. Make sure a proper font file is selected for *Version_Text* on the housing part. *TTNorms-Black.otf* is included in the repository.
6. Recompute the entire design by pressing CTRL+R, and check if the parts look alright.
7. Click on each part and then export as STL files (winder, housing, bowl, plunger).

By default, the design file sizing/dimensions are set to the "normal" range of mainspring winder. In order to obtain a "large" winder, please refer to the python generator [script](https://github.com/vishnu350/rs-mainspring-winder/blob/main/generate_stl.py) for the dimensions. The code is well commented.

To automatically generate the STL files for the various different sizes of all the RS winder parts, clone the repo and execute the Python FreeCAD script using the following command: <br> `freecadcmd generate_stl.py`

Use the [diff3d](https://github.com/bdlucas1/diff3d) Python tool to inspect the differences between your modified STL files vs the original STL file. It will provide a clear visual representation of your changes and help minimize any mistakes.