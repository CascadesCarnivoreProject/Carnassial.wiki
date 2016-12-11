# Add and Analyze Files From Another Service Visit
1. Choose File -> Add images and videos to image set...
2. Select the DS12 Tutorial Station\20161002FL\Cougars folder.  Hold down ctrl and select the Critters folder too (shift for select range, rather than select individually, will work too in this case).
![DS12 20161002FL add selection](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Tutorial/DS12%2020161002FL%20add%20selection.png)
3. Nine more files will be imported and total number of files in the image set rises to 14.
4. Analyze the cougars with age = various and group type = pair or age = juvenile, as appropriate.  The space bar (or View -> Play or pause video) plays and pauses the video.  Note that the second cougar doesn't step into the field of view until the end.
5. Navigate back to the last image from DS12 2 and step forward to the first image from DS12 3.  This transition goes backwards in time from 29-Aug-2016 08:07:45 to 29-Aug-2016 08:03:47 as files are added to images in alphabetical order based on their name.  To sort files by time choose Options -> Order files by date/time; note that the image slider moves and if you navigate through the cougars again files from DS12 3 now come before DS12 2.
6. Skip analyzing the two coyote images.  We'll come back to these shortly.
7. The next three images are of a chipmunk.  Since the chipmunk is in different places the easiest way to spot it is to switch back and forth between images as this makes the differences between them more obvious.  Carnassial also supports more formal differencing via the up and down arrows (View -> View next or previous difference and View combined image differences).  Navigate to the middle image of the three, note how difference from previous shows the chipmunk's path, difference from next shows where chipmunk’s headed, and the combined difference shows the chipmunk's position in the middle image.
![DS12 20161002FL chipmunk combined](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Tutorial/DS12%2020161002FL%20chipmunk%20combined.jpg)
8. Having located the critter, the next thing is to make sure it really is a chipmunk and not the similar appearing golden-mantled ground squirrel (_Spermophilus lateralis_) which occurs in this area.  The simplest differentiator is chipmunk (_Tamias_) stripes continue onto the head where the squirrel's stop on the neck.  One option for a closer look is to use + and -, the mouse wheel, or the usual finger gestures to zoom in and out on the image.  Ctrl+0 goes back to the full size view.  Another is to hit m to turn on the magnifier, optionally use u and d to zoom the magnifier in and out, and hit m again to turn it off.  (All of these commands can be accessed from the View menu.)
![DS12 20161002FL chipmunk magnifier](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Tutorial/DS12%2020161002FL%20chipmunk%20magnifier.jpg)
9. Enter the station and identification for the first of the three chipmunk images.
10. Press ctrl+1 to copy the data for the first chipmunk image into analysis 1.  Note the Analysis 1 button becomes enabled.
11. Move to the second chipmunk image and press 1 to paste the data from analysis 1.
12. Move to the third chipmunk image and press 1 again to paste the data from analysis 1.

Carnassial supports nine analyses, set with ctrl+1 through ctrl+9 and accessed with 1 through 9.  Data can also be copied and pasted between files (ctrl+c, ctrl+v) and any paste can be undone and redone (ctrl+z, ctrl+y) before moving to a different file.

# Applying a Camera Clock Correction
No clock runs exactly on time, particularly ones in lower cost cameras.  If one is lucky or has higher quality cameras error on the clock may be negligible.  But it's still common to touch up the time on the camera by a few minutes during servicing.  With poorer luck or longer service intervals clocks often get so far off as to impair diel analysis.  Carnassial offers correction for such errors.  To apply it

1. Navigate back to first image of cougars from DS12 2.  This will be image 8 and, if you drag the slider above the images, it'll show the number of the image.  This is purely a convenience step for setting the initial DateTime values for a custom selection.
2. Choose Select -> Custom... (alt+s, c) in the menu and hit alt+d, space and alt+s space to turn on the DateTime and Station parts of the custom selection.  Tab over to the station value and enter DS12 2 to select only the images from that camera.  The dialog will display "7 files match your query" at the lower right.  Hit alt+o to apply the selection.
![DS12 20161002FL custom selection](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Tutorial/DS12%2020161002FL%20custom%20selection.png)
3. Choose Edit -> Correct for camera clock drift... (alt+e, t).  A warning dialog about using a partial selection will appear; this is what you want, so hit alt+d to tick "Don't show this message again." and alt+o for Okay.
![DS12 20161002FL custom selection warning opt out](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Tutorial/DS12%2020161002FL%20custom%20selection%20warning%20opt%20out.png)
4. The clock correction dialog will appear.  Set the camera last correct and the clock drift measured to around 10AM on the morning of the service dates---25-Aug-2016 and 02-Oct-2016, respectively---and, since the camera measured 32 minutes slow, set the clock drift to 00:32:00 as shown below.  Note that the earliest and latest times change adjust as the service dates and clock drift are changed.  Hit alt+p to preview the changes.
![DS12 2 20161002FL clock correction](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Tutorial/DS12%202%2020161002FL%20clock%20correction.png)
5. Review the date/time changes and hit alt+a to apply them.

# Entering Data in Excel (or Another Spreadsheet)
1. Choose Select -> All files from the menu (alt+s, a).
2. Navigate to one of the two coyote images.  These will be number 10 and 11; you can press ctrl+g to go to one of them directly.  (This is just for illustrative purposes and isn't necessary for exporting, editing, and importing data.)
3. Choose File -> Export data for this image set as a .csv file and preview in Excel... (alt+f, e).
4. Excel will launch (or whatever other spreadsheet program you have installed and associated with the .csv extension).
5. Fill in the station and identification for the two coyote images.  (As noted above, your UTC offsets may differ.)
![DS12 20161002FL coyote Excel](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Tutorial/DS12%2020161002FL%20coyote%20Excel.png)
6. Save the file and exit Excel.
7. Choose File -> Import data from a .csv file....  A dialog will explain how the import process works.  Hit alt+o for Okay and you'll see the data fields for the coyote image update.

# Deleting Files
In most cases there will be files from cameras which don’t need to be analyzed or retained.  A common cause is wind triggers from moving shadows of vegetation.

1. Add some files to the image set to delete.  Choose File -> Add images and videos to image set... and select the DS12 Tutorial Station\20161002FL\DS12 2\101EK113 folder.  Five files of lodgepoles (_Pinus contorta var latifolia_) blowing in the wind will be added.
2. Navigate to these files and, after you’re satisfied there’s nothing of interest in them, go back to the first and hit delete to check the file’s Delete? box.  Carnassial will automatically move to the next image.  Repeat this until all five are marked for deletion.
3. Choose Edit -> Delete all files in the current selection marked for deletion and their data….  Review the confirmation dialog, tick the confirm box (alt+c, space), and hit Okay (alt+o).
4. The files will be removed from the image set and moved on disk as described in the dialog.

# So Now What?
1. Quit Carnassial (File -> Exit, alt+f, x).
2. Go forth and do cool things!

You can also [[Check out part III|Tutorial-part-III]] of the tutorial for a few more tips.