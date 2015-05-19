## Workflow of the visualizer

* **Application start**  
User can choose between application running in command-line interface or GUI. For CLI and GUI instructions see [usage](Usage-of-the-tool)
* **Load chosen board**  
Board specified by user is loaded into memory. Currently implemented boards are: _Beaglebone Black_, _Rapsberry Pi B+_, _CubieBoard 2_.
* **Load input XML file**  
XML file chosen by user is loaded into memory. If selected file doesn't exist, is a directory or his suffix is not _.xml_, application will cause error.
* **Parse XML file**  
Route from starting to ending point is parsed out of input XML file. If file is not valid XML or route is corrupted, application will cause error.
* **Component path rendering**  
Components are rendered into chosen board.
* **Resulting SVG/HTML is saved into output file**  
Resulting file of user-specified type is saved into directory also specified by user.
* **Output is shown (optional)**  
User can specify if resulting board will be shown after rendering. If HTML was chosen, window of default web browser is opened. SVG is shown in default picture visualizer.
* **End of application**  
If no errors occurred, application will end.



