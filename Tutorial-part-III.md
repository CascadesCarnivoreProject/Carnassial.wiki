# Other Common Tasks
[[Parts I|Tutorial-part-I]] and [[II|Tutorial-part-II]] of the tutorial introduce the core of Carnassial.  This third part highlights a few of the other commonly used features.

Also, the sidebar lists all of the other wiki pages.  For a top down description of Carnassial, rather than the bottom up approach of the tutorial, we suggest these two pages:

* [[Analysis Workflow]]
* [[Designing Templates]]

### Propagate Values
After adding images from a camera service typically the first thing to do is to log which camera they came from.  The quickest way is to bulk edit them.

1. Add the new files as described in [[part I|Tutorial-part-I]] or [[part II|Tutorial-part-II]].
2. If the image set has other files in it either deselect them with a custom selection (something like station = <nothing>) or get them out of the way by ensuring files are sorted by ID (uncheck Options -> Order files by date/time) and moving the first of the added files.
3. Right click on the station field and choose Copy forward to end... or Copy to all... as appropriate.  If only files from the station are selected Copy to all... is fine.  Otherwise moving to the first file added and choosing Copy forward to end... is the thing to do to avoid relabeling files from other cameras.
![propagate values](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Tutorial/propagate%20values.png)

More sophisticated edits beyond Carnassial's [[date and time manipulation|Dates and Times]], image classification, metadata integration, and deletion abilities can be made using the spreadsheet export and import process described in [[part II|Tutorial-part-II]].

### Moving Files
Frequently it's convenient to analyze files using the folder structure on or copied from a camera's SD card and then separate out files of particular interest.  For example, if you just picked up 6700 wind triggers and 11 cool images of the target species for your study you might want to upload just those 11 to a cloud drive to share.  It's tedious, time consuming, and error prone to navigate the seven directories from the camera, select each of those 11 files, and drag them around.  If you pick out those 11 files with a custom selection, choose File -> Move selected files..., and move them to a new folder then all you need to do is a select all in the folder and a single drag.  Plus their location gets updated in the Carnassial database.

As another example, we commonly use this approach to exclude uninteresting images by using identification ≠ <nothing> to exclude unanalyzed files and collect analyzed files from a service into a single folder.  Typically this picks out tens or hundreds of megabytes from tens or hundreds of gigabytes of timelapse images, wind triggers, and uninteresting video.  Maintaining free disk space and backing up data becomes a lot easier.

### Deleting Files
In most cases there will be files from cameras which don’t need to be analyzed or retained.  A common cause is wind triggers from moving shadows of vegetation.

1. Add some files to the image set to delete.  Choose File -> Add images and videos to image set... and select the DS12 Tutorial Station\20161002FL\DS12 2\101EK113 folder.  Five files of lodgepoles (_Pinus contorta var latifolia_) blowing in the wind will be added.
2. Navigate to these files and, after you’re satisfied there’s nothing of interest in them, go back to the first and hit delete to check the file’s Delete? box.  Carnassial will automatically move to the next image.  Repeat this until all five are marked for deletion.
3. Choose Edit -> Delete all files in the current selection marked for deletion and their data….  Review the confirmation dialog, tick the confirm box (alt+c, space), and hit Okay (alt+o).
4. The files will be removed from the image set and moved on disk as described in the dialog.

### Change the Time Zone
By default, when a template database (.tdb) is created Carnassial assumes the cameras are set to the same time zone as the computer where Carnassial is running.  File databases (.ddb) then inherit their time zone from the template.  For most studies the cameras and computers are physically close enough to each other this behavior is a good default.

In areas where daylight savings time is used Carnassial will pick up the daylight savings from the computer it runs on.  This works well if the cameras used also change their clocks for daylight savings time, either because their firmware supports it or because they're serviced frequently enough the error between daylight savings changes and their clocks being updated is insignificant.  For studies cameras using which lack daylight savings support (such as Bushnells), the default time zone can be changed by selecting Options -> Advanced image set options... in either Carnassial or the Template Editor.

In particular, when monitoring diel activity it's often convenient to set cameras to standard time as sunrise, sunset, and twilight calculators typically output standard time.  Standard time can also be convenient as it avoids the need to change clocks back and forth or apply corrections in Carnassial (Edit -> Adjust for daylight savings time...) to adjust data.

As an example,

1. Choose Options -> Advanced image set options...
2. Change the time zone to one which does not have daylight savings, such as (UTC-08:00) Co-ordinated Universal Time-08 or a zone more appropriate for your location.
3. Press alt+o for Okay.

The date/time of all new files added to the image set will now use this time zone.  If configured in the template, the associated UTC ([Coordinated Universal Time](https://en.wikipedia.org/wiki/Universal_Time)) offset will be displayed in the DateTime field.  If you make a mistake or need to change files' time zones use Edit -> Set time zone...

### Rename the Data File
The data you've entered is stored in a data file with a .ddb extension.  By default the data file has a name similar to the template (.tdb) file.  This works well when only one .tdb and .ddb are in use but can complicate tracking when multiple data files are in use.  To change the data file's name

1. Choose File -> Rename the data file...
2. Enter a new name and click the Okay button with alt+o.
![DS12 20160805FL Data file rename](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Tutorial/DS12%2020160805FL%20Data%20file%20rename.png)