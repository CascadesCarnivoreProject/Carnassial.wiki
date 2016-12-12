# Initial Setup and Adding Files to an Image Set
1. Download Carnassial if you haven't already.  (Instructions are on the [home page](../wiki).)
2. Download the [latest tutorial .zip file](../../Carnassial-Images/releases), right click on it, choose Extract All..., and select the folder where you want Carnassial to be placed.  Carnassial updates rather more often than the tutorial so it's OK if the tutorial version's lower than the Carnassial version.
3. Start Carnassial by double clicking USFS NRIS template.tdb from the tutorial .zip file.
4. Choose yes when prompted to select a folder and choose the DS12 Tutorial Station\20160825FL\Critters folder in the tutorial.
5. Carnassial's display will switch from the instructions tab to the image set tab, the five files in the Critters directory will be loaded into the image set, and you'll see a night time picture of a mule deer (_Odocoileus hemionus_, screenshot a bit below) taken in the infrared by one of our cameras along with some data to the right of it.

The fields in the data are either standard fields, meaning they're ones Carnassial uses internally, or ones defined in the template which are specific to a particular project or study.  You can change template fields at will but, for this tutorial, the fields are

* **File**: the name of the file.  Carnassial populates this standard field automatically.
* **RelativePath**: the path from the folder with the template (.tdb) to the file.  Carnassial populates this standard field automatically.
* **DateTime**: the date and time the image or video was taken.  For images Carnassial tries to get this from the EXIF information the camera (hopefully!) embeds and for videos it uses other strategies.  This is a complex topic with [[its own wiki page|Dates and Times]].
* **UtcOffset**: a somewhat specialized standard field.  More about this one below.
* **Station**: a unique identifier for the camera placement the image is collected from.  This field is defined in the template and is heavily used in data analysis as knowing which camera saw what is quite important in our work.  Like all template defined fields Carnassial doesn't have any preferences about how it's structured but we use a convention of <site ID> <camera ID> in our work as we often place multiple cameras in some type of array at a site.  In this case the site ID is DS12 and the camera ID is 3, as shown in the camera name displayed at the lower left of the image.
* **Identification**: a template defined field indicating what the camera saw.  More about this below.
* **Confidence**: a template defined field indicating how confident the analyst is in the identification.  We default this to high as usually it's pretty clear what identification to put.
* **Comments**: a template defined field with whatever extra notes might be of interest.
* **TriggerSource**: a template defined field indicating what caused the camera to collect the image.  We default this to motion as that's the majority of images but occasionally include timelapse (Bushnell calls it field scan) images.
* **Age**: a template defined field corresponding to the USFS NRIS database's age field.  We default this to adult as most files which are retained after analysis are of mature critters or critters sufficiently grown as to be difficult to distinguish from fully adult.
* **GroupType**: a template defined field corresponding to the USFS NRIS database's group type field.  We default this to single as most observations are of just one critter and so that minimizes data entry.
* **Activity**: a template defined field corresponding to the USFS NRIS database's activity field.  We default this to unknown as, most of the time, it's not possible to rigorously determine the critter's intent and we like to use the n/a and other options for other purposes.
* **Survey**: a template defined field containing the name of the survey.  This is not so useful within Carnassial itself but it's useful when merging data from multiple projects to obtain greater statistical power as it provides a pointer back to the source project and, thereby, an indication of who collected it under what protocol.  We set a default value in the template so it's just there for every file when data exported from Carnassial gets processed.
* **Delete?**: whether the image is tagged for deletion.  Carnassial uses this standard field to power the options for removing data and files under the Edit menu.

# Analyzing Files From a Service Visit
After going out to check a camera station, coming back, copying files off the cameras' SD cards, and adding the files to a Carnassial image set, the main thing is to fill in whatever data couldn't be automatically populated from default values or Carnassial filling in standard fields.  In this example this is the station and identification fields along with sometimes the comments field.  Fill these in for the deer:

1. As described above, the station identifier is at the lower left of the image.  Set the station to DS12 3.
2. Fill in an identification.  There's a number of ways of calling a deer is a deer but we've found it's usually most effective to focus on being consistent and not to try to be too specific or too rigid in classification in order to keep flexibility for dealing with the variety of things which cameras observe.  For example, mice and voles often don't cover enough pixels to be identified with any specificity.  So we log them with identification = small rodent and move on.  In this case we suggest just entering mule deer; if you type mu in the identification field Carnassial will autocomplete the rest.
3. One of the many things we use the comments field for is tracking sex in species where that can be determined from camera images.  Type bu and it'll autocomplete to buck.

This should look like the screenshot below.  If the UTC offset portion of the date and time shows a different value that's expected and explained in part III of this tutorial; don't worry about it for now.

![DS12 20160825FL first analyzed](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Tutorial/DS12%2020160825FL%20first%20analyzed.png)

All tasks in Carnassial can be performed with the mouse but using the keyboard is typically faster and less repetitive.  One can move to the next file by clicking the navigation bar above the image but it's faster to

1. Use the right arrow key to move to the next file (left arrow moves to the previous file).  If you were typing data enter or escape needs to be pressed first.
2. Use tab to move to the station field.  Type D and Carnassial will autocomplete it as DS12 3.
3. Hit tab again to move to the identification field.  Type m and Carnassial will again autocomplete it as mule deer.
4. Use the right arrow again to move to the next file, which is an image of a snowshoe hare (_Lepus americanus_).

For the hare

1. Tab and enter DS12 2's station ID.  This is the second camera in the DS12 array and observes the same tree as DS12 3.  Instead of retyping the field you can use the arrow keys or end and backspace to change the autocomplete of DS12 2 to 3.
2. Enter hare as the identification and right arrow to go to the second picture of the hare.
3. Since this is the hare again, press ctrl+p to paste the data entered for the previous file into this one.  Hovering the mouse over any of the Analysis buttons or the Paste previous button highlights the fields which are copied.

For the bobcat

1. Enter the station ID and identification.  Pressing the up arrow will change the station autocompletion from DS12 2 to DS12 3.  The down arrow can be used to move the other direction within autocompletions.

All keyboard shortcuts like the arrow keys for navigating and ctrl+p for pasting previous values are listed in Carnassial's menus.

# Continue in Part II
[[Move on to part II|Tutorial-part-II]] to add files from another station service and learn about some more analysis features.