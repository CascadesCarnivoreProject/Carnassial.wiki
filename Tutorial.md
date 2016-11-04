# Initial Setup and Adding Files to an Image Set
1. Download Carnassial if you haven't already.  (Instructions are on the [home page](../wiki)).
2. Download the [latest tutorial .zip file](../../Carnassial-Images/releases), right click on it, choose Extract All..., and select the folder where you want Carnassial to be placed.  Carnassial updates rather more often than the tutorial so it's OK if the tutorial version's lower than the Carnassial version.
3. Start Carnassial by double clicking Carnassial.exe.
4. Navigate to File -> Load template, images, and videos… in the menu and select USFS NRIS template.tdb from the tutorial.  We use a variation of this template in our work as it's compatible with the reporting requirements associated with our research permits on some of the US National Forests the Cascade Carnivore Project collaborates with.  It's likely also reasonable starting point for other surveys but, if you happen to have similar contractual obligations with the US Forest Service, be sure to talk with your local folks and identify any adjustments they need.
5. Choose yes when prompted to select a folder and choose the DS12 Tutorial Station\20160825FL\Critters folder in the tutorial.  Carnassial has no preferences about folder structure or where images and videos are placed but we've found it helpful to follow a convention of <station name>\<service date><initials>.  In this case the station name has a unique identifier, DS 12, and a friendly name, Tutorial Station, to help remember it by.  The images in this Critters folder are from the service on August 25th, 2016 and therefore go in a folder with a name starting with 20160825 to simplify keeping track of which files were retrieved from the cameras when.  The FL bit would be first and last initials of whoever did the servicing.  We often have multiple people working on a project and making it easy to see who did which services is handy for coordination.
6. Carnassial's display will switch from the instructions tab to the image set tab, the five files in the Critters directory will be loaded into the image set, and you'll see a night time picture of a mule deer (_Odocoileus hemionus_, screenshot a bit below) taken in the infrared by one of our cameras along with some data to the right of it.

The fields in the data are either standard fields, meaning they're ones Carnassial uses internally, or ones defined in the template which are specific to a particular project or study.  You can change template fields at will but, for this tutorial, the fields are

* **File**: the name of the file.  Carnassial populates this standard field automatically.
* **RelativePath**: the path from the folder with the template (.tdb) to the file.  Carnassial populates this standard field automatically.
* **DateTime**: the date and time the image or video was taken.  For images Carnassial tries to get this from the EXIF information the camera (hopefully!) embeds and for videos it uses other strategies.  This is a complex topic and [[has a dedicated wiki page|Managing Dates and Times]].
* **UtcOfset**: a somewhat specialized standard field.  More about this one below.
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
2. Fill in an identification.  There's a number of ways of calling a deer is a deer but we've found it's usually most effective to focus on being consistent and not to try to be too specific or too rigid in classification in order to keep flexibility for dealing with the variety of things which cameras observe.  For example, mice and voles often don't cover enough pixels to be identified with any specificity.  So we log them with identification = small rodent and move on.  In this case we suggest just calling the deer a deer.
3. One of the many things we use the comments field for is tracking sex in species where that can be determined from camera images.  Type in buck.

This should look like the screenshot below.  If the UtcOffset field shows a different value that's expected and explained later in this tutorial; don't worry about it for now.

![DS12 20160825FL first analyzed](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/v2.2.0.0/Wiki/Tutorial/DS12%2020160825FL%20first%20analyzed.jpg)

All tasks in Carnassial can be performed with the mouse but using the keyboard is typically faster and less repetitive.  One can move to the next file by clicking the navigation bar above the image but it's faster to

1. Use the right arrow key to move to the next file (left arrow moves to the previous file).
2. Use tab to move to the station field.  Type D and Carnassial will autocomplete it as DS12 3.
3. Hit tab again to move to the identification field.  Type d and Carnassial will autocomplete it as deer.
4. Press escape to back out of the identification field and right arrow again to move to the next file, which is an image of a snowshoe hare (_Lepus americanus_).

For the hare

1. Tab and enter DS12 2's station ID.  This is the second camera in the DS12 array and observes the same tree as DS12 3.  Instead of retyping the field you can use the arrow keys or end and backspace to change the autocomplete of DS12 2 to 3.
2. Enter hare as the ID and escape and right arrow to go to the second picture of the hare.
3. Since this is the hare again, press c to copy the data entered for the previous file.  Hovering the mouse over the Copy previous value button highlights the fields which are copied.

All keyboard shortcuts like the arrow keys for navigating and c for copy are listed in Carnassial's menus.

The data you've entered is stored in a data file with a .ddb extension.  By default the data file has a name similar to the template (.tdb) file.  This works well enough when only one .tdb and .ddb are in use but can complicate tracking when multiple data files are in use.  To change the data file's name

1. Choose File -> Rename the data file...
2. Enter a new name and click the Okay button with alt+o.
![DS12 20160805FL Data file rename](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/v2.2.0.0/Wiki/Tutorial/DS12%2020160805FL%20Data%20file%20rename.png)

# Change the Time Zone
By default, when an image set is created Carnassial assumes the cameras are set to the same time zone as the computer where Carnassial is running.  For most studies the cameras and computers are physically close enough to each other this is the case and it's also often the case that if the computers follow daylight savings Time the cameras do as well, either because their firmware supports it or because they're serviced frequently enough the error between Daylight Savings changes and their clocks being updated is insignificant.  For geographically large studies or, more commonly, studies cameras using lack daylight savings support, this default can be changed.  In particular, when monitoring diel activity it's often convenient to set cameras to standard time as sunrise, sunset, and twilight calculators typically output standard time.  Standard time can also be convenient as it avoids the need to change clocks back and forth or apply corrections in Carnassial (Edit -> Adjust for daylight savings time...) to adjust data.

As an example,

1. Choose Options -> Advanced -> Image Set Options...
2. Change the time zone to one which does not have daylight savings, such as (UTC-08:00) Co-ordinated Universal Time-08 or another zone appropriate for your location.
3. Press alt+o for Okay.

The date/time of all new files added to the image set will now use this timezone and the associated UTC ([Coordinated Universal Time](https://en.wikipedia.org/wiki/Universal_Time)) offset will be displayed in the UtcOffset field.  If you make a mistake or need to change files' time zones Edit -> Set time zone... fixes things up.

# Add and Analyze Files From Another Service Visit
1. Choose File -> Add images and videos to image set...
2. Select the DS12 Tutorial Station\20161002FL\Cougars folder.  Hold down ctrl and select the Critters folder too (shift for select range, rather than select individually, will work too in this case).
3. Nine more files will be imported and total number of files in the image set rises to 14.
![DS12 20161002FL add selection](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/v2.2.0.0/Wiki/Tutorial/DS12%2020161002FL%20add%20selection.png)
4. Analyze the cougars with age = various and group type = pair or age = juvenile, as appropriate.  The space bar (or View -> Play or pause video) plays and pauses the video.  Note that the second cougar doesn't step into the field of view until the end.
5. Navigate back to the last image from DS12 2 and step forward to the first image from DS12 3.  This transition goes backwards in time from 29-Aug-2016 08:07:45 to 29-Aug-2016 08:03:47 as files are added to images in alphabetical order based on their name.  To sort files by time choose Options -> Order files by date/time; note that the image slider moves and if you navigate through the cougars again files from DS12 3 now come before DS12 2.
6. Skip analyzing the two coyote images.  We'll come back to these shortly.
7. The next three images are of a chipmunk.  Since the chipmunk is in different places the easiest way to spot it is to switch back and forth between images as this makes the differences between them more obvious.  Carnassial also supports more formal differencing via the up and down arrows (View -> View next or previous difference and View combined image differences).  Navigate to the middle image of the three, note how difference from previous shows the chipmunk's path, difference from next shows where chipmunk’s headed, and the combined difference shows the chipmunk's position in the middle image.
![DS12 20161002FL chipmunk combined](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/v2.2.0.0/Wiki/Tutorial/DS12%2020161002FL%20chipmunk%20combined.jpg)
8. Having located the critter, the next thing is to make sure it really is a chipmunk and not the similar appearing golden-mantled ground squirrel (_Spermophilus lateralis_) which occurs in this area.  The simplest differentiator is chipmunk (_Tamias_) stripes continue onto the head where the squirrel's stop the neck.  One option for a closer look is to use + and -, the mouse wheel, or the usual finger gestures to zoom in and out on the image.  Ctrl+0 goes back to the full size view.  Another is to hit m to turn on the magnifier, optionally use u and d to zoom the magnifier in and out, and hit m again to turn it off.  (All of these commands can be accessed from the View menu.)
![DS12 20161002FL chipmunk magnifier](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/v2.2.0.0/Wiki/Tutorial/DS12%2020161002FL%20chipmunk%20magnifer.jpg)
9. Enter the station and identification for all three of the chipmunk images.

# Applying a Camera Clock Correction
No clock runs exactly on time, particularly ones in lower cost cameras.  If one is lucky or has higher quality cameras the accumulated error on the clock may be negligible but it's common to touch up the time on the camera by a few minutes during servicing.  With poorer luck or longer service intervals clocks often get so far off as to impair diel analysis.  Carnassial offers correction for such errors.  To apply it

1. Navigate back to first image of cougars from DS12 2.  This will be image 8 and, if you drag the slider above the images, it'll show the number of the image.  This is purely a convenience step for setting the initial DateTime values for a custom selection.
2. Choose Select -> Custom... (alt+s, c) in the menu and hit alt+d, space and alt+s space to turn on the DateTime and Station parts of the custom selection.  Tab over to the station value and enter DS12 2 to select only the images from that camera.  The dialog will display "7 files match your query" at the lower right.  Hit alt+o to apply the selection.
![DS12 20161002FL custom selection](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/v2.2.0.0/Wiki/Tutorial/DS12%2020161002FL%20custom%20selection.png)
3. Choose Edit -> Correct for camera clock drift... (alt+e, t).  A warning dialog about using a partial selection will appear; this is what you want, so hit alt+d to tick "Don't show this message again." and alt+o for Okay.
![DS12 20161002FL custom selection warning opt out](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/v2.2.0.0/Wiki/Tutorial/DS12%2020161002FL%20custom%20selection%20warning%20opt%20out.png)
4. The clock correction dialog will appear.  Set the camera last correct and the clock drift measured to around 10Am on the morning of the service dates---25-Aug-2016 and 02-Oct-2016, respectively---and, since the camera measured 32 minutes slow, set the clock drift to 00:32:00 as shown below.  Note that the earliest and latest times change adjust as the service dates and clock drift are changed.  Hit alt+p to preview the changes.
![DS12 2 20161002FL clock correction](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/v2.2.0.0/Wiki/Tutorial/DS12%202%2020161002FL%20clock%20correction.png)
5. Review the date/time changes and hit alt+a to apply them.

# Entering Data in Excel (or Another Spreadsheet)
1. Choose Select -> All files from the menu (alt+s, a).
2. Navigate to one of the two coyote images (these will be number 10 and 11).
3. Choose File -> Export data for this image set as a .csv file and preview in Excel... (alt+f, e).
4. Excel will launch (or whatever other spreadsheet program you have installed and associated with the .csv extension).
5. Fill in the station and identification for the two coyote images.  (As noted above, your UTC offsets may differ.)
![DS12 20161002FL coyote Excel](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/v2.2.0.0/Wiki/Tutorial/DS12%2020161002FL%20coyote%20Excel.png)
6. Save the file and exit Excel.
7. Choose File -> Import data from a .csv file....  A dialog will explain how the import process works.  Hit alt+o for Okay and you'll see the data fields for the coyote image update.

# So Now What?
1. Quit Carnassial (File -> Exit, alt+f, x).
2. Go forth and do cool things!
