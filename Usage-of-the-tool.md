# Running the application  
## Graphical user interface (GUI)
Run application with single **-g** argument. Tool will start in following simple GUI mode.

[[images/gui.png|alt=Application GUI]]

## Command-line interface (CLI)  
* **-i=\<path\> (mandatory)**  
Absolute or relative path to input XML file.
* **-o=\<path\> (mandatory)**  
Absolute or relative path to output directory.  
* **-s (optional)**  
With this flag used, output of application will be shown after completion.
* **-f=\<output_type\> (mandatory)**  
Specifies type of output file. You can use either **svg** or **html**
* **-d=\<desk_type\> (mandatory)**  
Specifies board to be used. You can choose from: **beaglebone** (Beaglebone Black) or **raspberry** (Raspberry Pi B+) or **cubieboard** (CubieBoard 2)