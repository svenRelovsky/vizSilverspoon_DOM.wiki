# Running the application  
## Graphical user interface (GUI)
Run application without argument. Tool will start in following simple GUI mode.

![GUI MODE](http://www.imagehosting.cz/?v=vber045.png)

## Command-line interface (CLI)  
* **-i=\<path\> (mandatory)**  
Absolute or relative path to input XML file.
* **-o=\<path\> (mandatory)**  
Absolute or relative path to output directory.  
* **-s (optional)**  
Specifies type of output file. You can use either **svg** or **html**
* **-d=\<desk_type\> (mandatory)**  
Specifies board to be used. You can choose from: **beaglebone** (Beaglebone Black) or **raspberry** (Raspberry Pi B+) or **cubieboard** (CubieBoard 2)