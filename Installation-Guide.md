### Required software
This project uses [ToolboxToolbox](https://github.com/ToolboxHub/ToolboxToolbox) to manage dependencies. Please refer to the ToolboxToolbox repository for installation instructions. Be sure to follow the steps to properly set up your environment to make use of the [project](https://github.com/ToolboxHub/ToolboxToolbox/wiki/Working-with-Toolboxes-and-Projects) feature of ToolboxToolbox.

### Installation
Clone this repository into the designated ToolboxToolbox project directory on your system. Then modify the local hook template file contained in the `configuration` folder to match your system by changing the `sharedRootDir` variable on line 67. This variable refers to where the image and scene data as well as model calculation outputs should be stored. It defaults to a folder called `output` within your Matlab `userpath`. Once you have made the appropriate edit to the local hook template, move it to your ToolboxToolbox local hook directory. Then in Matlab running the following command will download and set up the necessary dependencies for this project on your system:

`tbUseProject('BLIlluminationDiscriminationCalcs','runLocalHooks',true)`.

### File Directory Setup
Prior to any calculations, please run the `setUpDirectories` function. This makes sure that the directory structure within the directory to which `sharedRootDir` points is set up appropriately for this project. This only needs to be run once unless you accidentally or purposefully alter the local file structure in the directory that contains these files.