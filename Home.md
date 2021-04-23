# Airlocalize how-to guide

## Before you get started
- Matlab needs to be pre-installed, along with the following Matlab toolboxes: Image Processing Toolbox, Optimization Toolbox
- Download the AIRLOCALIZE folder containing the code to your computer.
- Add the AIRLOCALIZE folder (including its subfolders) to Matlab's path: On Matlab's Home tab, in the Environment section, click 'Set Path'. Click 'Add with subfolders' and select the AIRLOCALIZE folder. (see https://www.mathworks.com/help/matlab/matlab_env/add-remove-or-reorder-folders-on-the-search-path.html)

## Analyze an image with the visual interface
This is the easiest way to get started. You only need your image file (tif, single color channel file; can be either 2D or 3D). You will be able to set all parameters visually. Let's demonstrate that on one of the example files.

To launch airlocalize, type `AIRLOCALIZE();` in the Matlab command line:
![command line launch](https://github.com/timotheelionnet/AIRLOCALIZE/blob/main/doc/CommandLineGUI2.png)

You will then be asked to choose the analysis mode. We will start with `Single Image File`, which lets you process a single file containing either a 2D image or a 3D z-stack. Select the `Single Image File` button, then click `Next`
 ![SelectFileMode_SingleImg.png](https://github.com/timotheelionnet/AIRLOCALIZE/blob/main/doc/SelectFileMode_SingleImg.png)


Select the `3DsmFISH_humCells.tif` image located in the `examples` subfolder:
![FileChoice](https://github.com/timotheelionnet/AIRLOCALIZE/blob/main/doc/FileChoice.png)

In the next window, we choose to:
- set the parameters of the spot size and threshold intensity for the spots interactively (check the two radio buttons marked by the red arrows below)
- output an image that reconstructs the spots detected (check the radio button marked by a green arrow)
- all other parameters can be left to default.
![parameters window](https://github.com/timotheelionnet/AIRLOCALIZE/blob/main/doc/ParametersWindow.png)




