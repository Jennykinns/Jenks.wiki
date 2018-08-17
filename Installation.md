## Automatic Installation (Windows only)

* Download the [latest installer](https://github.com/Jennykinns/Jenks/releases)
* Run the installer, if necessary change the install directory to your Maya directory.
* Optional: To avoid conflict of existing ```userSetup.mel``` file, manual installation may be required - to do this simply add the following lines to your ```userSetup.mel``` file:
```
$mayaDir=`getenv "MAYA_APP_DIR"`;

//Jenks Pipeline Menu
$pipeMenuLoc = $mayaDir + "/scripts/Jenks/scripts/pipelineMenu";
string $command = "source \""+$pipeMenuLoc+"\"";
eval $command;
```


## Manual Installation

* Download the [latest source release](https://github.com/Jennykinns/Jenks/releases), extract the contents to:
```
(Linux)$HOME/maya/scripts/
(Mac OS X)$HOME/Library/Preferences/Autodesk/maya/scripts/
(Windows) \Users\<username>\Documents\maya\scripts\
```
NOTE: The folder structure should be:
```
./maya/scripts/Jenks/[lots of folders and files]
```

To get the menu in Maya, copy the ```userSetup.mel``` to the scripts folder as well. Or add the following to an existing userSetup file:
```
$mayaDir=`getenv "MAYA_APP_DIR"`;

//Jenks Pipeline Menu
$pipeMenuLoc = $mayaDir + "/scripts/Jenks/scripts/pipelineMenu";
string $command = "source \""+$pipeMenuLoc+"\"";
eval $command;
```