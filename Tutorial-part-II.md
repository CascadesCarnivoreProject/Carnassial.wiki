# Add and Analyze Files From Another Service Visit
1. Choose File -> Add images and videos to image set...
2. Select the DS12 Tutorial Station\20161002FL\Cougars folder.  Hold down ctrl and select the Critters folder as well (holding down shift for select range, rather than select individually, will work too in this case).
![DS12 20161002FL add selection](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Tutorial/DS12%2020161002FL%20add%20selection.png)
3. Nine more files will be imported and total number of files in the image set rises to 14.
4. Move to the next image.  This will be the first of the nine files just added.
5. Enter the station and identification for the cougars (_Puma concolor_) along with group type = pair and age = various.
6. Press ctrl+1 to copy your analysis to analysis slot 1.  The Analysis 1 button next to the Paste previous button will enable.
7. Move to the next file (7 of 14) and press 1 to paste in the data from analysis 1.

Carnassial has nine analysis slots which are set by ctrl+1, ctrl+2, ... ctrl+9 and applied by pressing 1, 2, ... 9.  Use them.  They're the fastest way to enter data.

1. Move to the next image (8 of 14) and enter data for the individual cougar with whatever combination of analysis application, copy/paste, and edits you like.  Note the station changes to DS12 3.
2. Move to the next file (9 of 14) and enter data as you see fit.  The space bar (or View -> Play or pause video) plays and pauses the video.  Note that the second cougar doesn't step into the field of view until the end.  Bushnell doesn't indicate the camera name for videos but this is from station DS12 3.
3. Return to the last image from DS12 2 (7 of 14 with two cougars) by pressing left arrow and note the time.  Move back to the single cougar picture from DS12 3 (8 of 14).  This transition goes backwards in time from 29-Aug-2016 08:04:28 to 29-Aug-2016 08:03:47 as files are added to image sets in alphabetical order based on their name.
4. To sort files by time choose instead choose Options -> Order files by date/time from the menu.  Note that the navigation slider above the image moves.

If you navigate through the cougars again the files from DS12 3 now come before the ones from DS12 2.

1. Press ctrl+g and enter 10 to go to image 10.  Skip analyzing the two coyote images as we'll come back to these shortly.
2. The last three images are of a chipmunk (12-14 of 14).  Since the chipmunk is in different places the easiest way to spot it is to switch back and forth between images as this makes differences between them more obvious.  Carnassial also calculates and displays differences between images (in the menu, View -> View next or previous difference and View combined image differences).  Navigate to the middle image of the three (13 of 14) and press the up arrow to show the difference from the next file.  Press the up arrow again to show the difference from the previous file and a third time to return to the middle image.
3. Press the down arrow to show the differences between the middle file and the files before and after it.  This picks out chipmunk's position in the middle image.
![DS12 20161002FL chipmunk combined](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Tutorial/DS12%2020161002FL%20chipmunk%20combined.png)

Having located the critter, the next thing is to make sure it really is a chipmunk and not the similar appearing golden-mantled ground squirrel (_Spermophilus lateralis_) which occurs in this area.  The simplest differentiator is chipmunk (_Tamias_) stripes continue onto the head where the squirrel's stop on the neck.

1. Press the down arrow again to return to the middle image if you haven't already.  Pressing + and -, using the mouse wheel, or the usual finger gestures zooms in and out on the image to get a better look at the chipmunk.  Ctrl+0 goes back to the full size view.
2. Another option is to press m to turn on the magnifier, optionally use u and d to zoom the magnifier in and out, and press m again to turn it off.  (All of these commands can be accessed from the View menu.)
![DS12 20161002FL chipmunk magnifier](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Tutorial/DS12%2020161002FL%20chipmunk%20magnifier.png)
3. Enter the station and identification for the chipmunk images and load it into an analysis by pressing the control key and a number (from 1-9).
4. Apply this analysis to the other two chipmunk images.

# Entering Data in Excel (or Another Spreadsheet Program)
1. Navigate to one of the coyote images, number 10 or 11.  This is just for illustrative purposes and isn't necessary for exporting, editing, and importing data.
2. Choose File -> Export selected data -> to an .xlsx file and open... (alt+f, p, p).
4. Excel will launch (or whatever other spreadsheet program you have installed and associated with the .xlsx extension).
5. Fill in the station and identification for the two coyote images.  (As noted above, your UTC offsets may differ.)
![DS12 20161002FL coyote Excel](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Tutorial/DS12%2020161002FL%20coyote%20Excel.png)
6. Save the file and exit Excel.
7. Choose File -> Import data... (alt+f, m).  A dialog will explain how the import process works.  Hit alt+o for Okay and then select the .xlsx you just edited.  The import will run and you'll see the data fields for the coyote image update.

# Camera Clock Correction
No clock runs exactly on time, particularly ones in lower cost cameras.  If temperatures are right or one has higher quality cameras error on the clock may be negligible.  But it's still common to touch up the time on the camera by a few minutes during servicing.  With poorer luck or longer service intervals clocks often get so far off as to impair data analysis.  Carnassial offers correction for such errors.  To apply it

1. Press ctrl+g again and enter 8 to back to the first image of cougars from DS12 2.  This is purely a convenience step for setting the initial DateTime values for a custom selection.
2. Choose Select -> Custom... (alt+s, c) in the menu and press alt+d, space and then alt+s, space to turn on the first DateTime and the Station part of the custom selection.  Tab over to the station value and enter DS12 2 to select only the images from that camera.  The dialog will display "7 files match your query" at the lower right.  Press alt+o to apply the selection.
![DS12 20161002FL custom selection](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Tutorial/DS12%2020161002FL%20custom%20selection.png)
3. Choose Edit -> Multiple files -> Correct for camera clock drift... (alt+e, t).  The clock correction dialog will appear.  Set the camera last correct and the clock drift measured to around 10AM on the morning of the service dates---25-Aug-2016 and 02-Oct-2016, respectively---and, since the camera measured 32 minutes slow, set the clock drift to 00:32:00 as shown below.  Note that the earliest and latest times adjust as the service dates and clock drift are changed.  Press enter to preview the changes.
![DS12 2 20161002FL clock correction](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Tutorial/DS12%202%2020161002FL%20clock%20correction.png)
5. Review the date/time changes and press alt+a to apply them.

# So Now What?
1. Quit Carnassial (alt+f, x).
2. Go forth and do cool things!

You can also [[Check out part III|Tutorial-part-III]] of the tutorial for a few more tips.