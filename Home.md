# Download and Install
<img align="right" alt="Sierra Nevada red fox (Vulpes vulpes necator)" src="https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Home/VUVU-20160824-158-web.jpg">Getting started with Carnassial is quick:

1. Go to the [releases page](https://github.com/CascadesCarnivoreProject/Carnassial/releases) and download the .zip file for the most recent release.
2. Right click on the .zip file, choose Extract All..., and select the folder where you want Carnassial to be placed.
3. When extraction completes the folder will open.  Double click Carnassial.exe.

Carnassial checks for updates every day or two and will let you know if a new version's available.  Just repeat these three steps to get a new version.

In unlikely circumstances you may get an initialization message saying you must first install v4.0.30319 of the .NET framework or similar.  If this happens just install [.NET 4.6 from here](https://support.microsoft.com/en-us/kb/3045560).

# Tutorial
To use Carnassial you need a template database file (.tdb) and some camera files.  Start with [[the first part of the tutorial|Tutorial part I]] to get an example template, files, and learn how to use Carnassial.

# About
Camera stations (also referred to as trail, game, and remote cameras or camera traps) are placed in the field, where they automatically take images (and even videos) at either regular intervals (_e.g._, every 5 minutes, every hour), or when motion is detected (_e.g_, an animal moving in front of the camera). Land managers and researchers use camera traps for many purposes but, primarily to

1. track entities, such as wildlife, people, or vegetation
2. track conditions, such as weather or visibility

observed over time.  Cameras are serviced by field staff, typically every month or two, and the images retrieved copied into one or more computer folders referred to as an image set.  An analyst then visually examines each image or video for features of interest to their project and either deletes the file or enters data describing those features.  Thousands of images in dozens of folders are routine for larger studies.

Carnassial simplifies this last visual examination and data entry step. The coordinating scientist or project manager uses the Template Editor creates a custom template that defines the project-specific data that he or she wants collected.  An analyst then open that template in Carnassial and loads one or more folders containing images and/or videos (the image set).  Carnassial goes through all the files and extracts information from them (such as the date and time taken), and categorizes unusual images including dark ones (nighttime) and corrupted images. Carnassial then displays a series of fill-in fields corresponding to the desired data recorded in the template, along with the image or video. The analyst then goes through the images and videos and enters data by typing, selecting from menus, or (for counting) simply clicking on entities in the image.

Because much data entry is repetitive Carnassial allows default values to be set, offers autocompletion, and provides numerous bulk edit facilities.  Because the analyst may have to find and identify small details in an image or video a magnifying glass, pan and zoom capabilities, and several image enhancement methods are available.  Because data has to be manipulated by other software (Excel, [CritterShell](https://github.com/CascadesCarnivoreProject/CritterShell), [R](https://www.rstudio.com/) or other statistical packages, _etc._) all data is exportable as and importable from CSV files. Carnassial has many other features described in this wiki.

<p align="center"><img alt="Northern flying squirrel (Glaucomys sabrinus)" src="https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Home/GLSA-20160731-885.jpg"></p>