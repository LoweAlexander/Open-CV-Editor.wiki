# Open-CV-Editor
## What is the Purpose of Open-CV-Editor?
This software is intended to provide a GUI to apply predefined openCV transformations to user uploaded images.  This is to be achieved through a layer tree, whereby each layer in the tree represents a series of transformations.  Each layer is then combined by a specified operation to build a final image.  Initially, it will be build for Windows (although some of the underlying functionality may be transferable).

***

## Input and Output
The software will give four save/load options on the main control panel as described below.
### Load Image
Bring an image into the software.  This is the root image to be transformed.

### Save Image
Save the image with all transformations applied in specified format.  

### Save Layers
Save the layer tree to a `.JSON` file for future use.  The syntax will be as follows:
```
{
    {
        "image": "image_1.png",
        "layer_operation": "+"
        "transformations": {
            "transformation_1" : [param_1, param_2, ... , param_n],
            "transformation_2" : [param_1, param_2, ... , param_n],
                   .
                   .
                   .
            "transformation_n" : [param_1, param_2, ... , param_n],
        }
    }
    {
        "image": "image_2.png",
        "layer_operation": "+"
        "transformations": {
            "transformation_1" : [param_1, param_2, ... , param_n],
            "transformation_2" : [param_1, param_2, ... , param_n],
                   .
                   .
                   .
            "transformation_n" : [param_1, param_2, ... , param_n],
        }
    }
        .
        .
        .
    {
        "image": "image_n.png",
        "layer_operation": "+"
        "transformations": {
            "transformation_1" : [param_1, param_2, ... , param_n],
            "transformation_2" : [param_1, param_2, ... , param_n],
                   .
                   .
                   .
            "transformation_n" : [param_1, param_2, ... , param_n],
        }
    }
}
```
where for each n, `transformation_n` represents a named functionality in the `openCV_functions.py` module.  Image_1 is the base image and each subsequent image can be specified.  During operation a temporary file `LT_temp.JSON` will be created and maintained with changes set by user input.  This file can the be saved to a permanent location by the user for future use.

### Load Layers
Load a `.JSON` file describing a layer tree and apply this to the current loaded image.

***

## The Roadmap
### The App Mainbody
* Mainbody basic construction and layout - set out the fundamental structure for the software, initial 'hello world' type works and draw the image to the window.
* Image Preview manipulation - add the ability to move the image in the window and adjust scale
* Layer preview/selection panel - procedurally generate an interactive graphical representation of the layer tree, allowing the user to add to, arrange and organise the tree
* Layer parameter selection panel - procedurally arrange input widget to allow user control over layer parameters
* Add change log to track changes to the layer tree
* Load/save panel - implement the load/save functionality described below

### Functionality (`openCV_functionality.py`)
* openCV functions
    1. `add_` function methods - add references to transformation functions and their order of application within a layer
    2. `order_` function methods - change position of reference to transformation functions within a layer
    3. `remove_` function methods - remove references to transformation functions

### Layer Tree Interpreter (`JSON_interpret.py`)
* check `LT_temp.JSON` for errors
* attempt to resolve errors in `LT_temp.JSON`
* decode `LT_temp.JSON` into a layer tree

### Input and Output (`saveHandler.py`)
* Load Image - initial loading of image to be edited
    1. check image type
    2. interaction with Windows file system
* Save Image - save image to specified folder in specified format
    1. 'Final' application of layer tree transformation to image
    2. interaction with Windows file system
    3. methods for saving as alternate file formats
    4. added `saved` marker to changelog
* Save Layer Tree - save the current layer tree to `.JSON` file
    1. check for pre-existing `.JSON` file of same name
    2. check for changes in change log
    3. interaction with Windows file system
    4. duplicate and rename `LT_temp.JSON` to intended save file location
* Load Layer Tree - load a layer tree `.JSON` file
    1. interaction with Windows file system
    2. import `.JSON` file
    3. check for errors in .JSON file
    4. copy imported `.JSON` file as `LT_temp.JSON`
    5. run `.JSON` interpreter

***

## Future functionality (i.e. lower priority)
* Implementation on alternate operating systems
* Show/hide layers - toggle whether a layer/ transformation is applied to the image.
* Layer tree output - generate a python file containing a function applying the transformations of a given layer tree.
* Beautification - address aesthetic of software
* Installer - check versions and compatibility + necessary surrounding file structure.
* Compile as executable