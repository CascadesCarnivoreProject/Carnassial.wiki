# Initial Setup and Adding Files to an Image Set
1. Download Carnassial if you haven't already.  (Instructions are on the [home page](../wiki).)
2. Download the [latest tutorial .zip file](../../Carnassial-Images/releases), right click on it, choose Extract All..., and select the folder where you want Carnassial to be placed.  Carnassial updates rather more often than the tutorial so it's OK if the tutorial version's lower than the Carnassial version.
3. Start Carnassial by double clicking USFS NRIS template.tdb from the tutorial .zip file.
4. Choose yes when prompted to select a folder and choose the DS12 Tutorial Station\20160825FL\Critters folder in the tutorial.
5. Carnassial's display will switch from the instructions tab to the image set tab, the five files in the Critters directory will be loaded into the image set, and you'll see a night time picture of a mule deer (_Odocoileus hemionus_, screenshot a bit below) taken in the infrared by one of our cameras along with some data to the right of it.

If you're curious there's a wiki page with details on the [[data fields|Data-fields]] but it's probably not the important thing at the moment.

# Analyzing Files From Cameras
After going out to check camera stations, coming back, copying files off the cameras' SD cards, and adding the files to a Carnassial image set, the main thing is to enter whatever data couldn't be automatically populated from default values or Carnassial filling in standard fields.  In this tutorial the data to enter is the station and identification fields along with sometimes the comments field.

All tasks in Carnassial can be performed with the mouse but using the keyboard is usually faster.  In Windows, pressing the tab key moves forward through user interfaces and pressing shift+tab moves backwards.  If an alt key is pressed, underscores appear below letters and pressing alt+letter moves to the corresponding location.

1. The station identifier at lower left in the image.  Use tab or alt+t to move to the station field, type DS12 3, and press enter.
2. Move to the identification field using tab or alt+i.  There's a number of ways of calling a deer a deer but we've found it's most effective to focus on being consistent and not to try to be too specific or too rigid in classification.  For example, mice and voles often don't cover enough pixels to be identified with any specificity.  So we log them with identification = small rodent and move on.  In this case we suggest just entering mule deer; if you type mu in the identification field Carnassial will autocomplete the rest.
3. Move to the trigger source field and type c to change the source from environment to critter. The primary purpose of this field is identifying timelapse images (Bushnell calls them field scan) for weather and missed wildlife triggers but it defaults to environment as wind is usually the most common trigger source.
4. One use of the comments field is tracking sex (in species where that can be determined from camera images).  Type b and it'll autocomplete to buck.  Press enter.

This should look like the screenshot below.

![DS12 20160825FL first analyzed](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Tutorial/DS12%2020160825FL%20first%20analyzed.png)

1. Use the right arrow key to move to the next file (left arrow moves to the previous file).  If you were typing data enter or escape needs to be pressed first.
2. Move to the station field.  Type D and Carnassial will autocomplete it as DS12 3.  Press enter.
3. Move to the identification field again.  Type m and Carnassial will autocomplete it as mule deer.  Press enter.
4. Repeat for the trigger source and comment fields.
5. Use the right arrow again to move to the next file, which is an image of a snowshoe hare (_Lepus americanus_).

For the hare

1. Enter DS12 2's station ID.  This is the other camera in the DS12 array and observes the same tree as DS12 3.  Instead of retyping the field you can use the arrow keys or end and backspace to change the autocomplete of DS12 2 to 3.
2. Enter hare as the identification and critter as the trigger type.
3. Use right arrow to go to the second picture of the hare.
4. Since this is the hare again, press ctrl+p to paste the data entered for the previous file into this one.  Hovering the mouse over the Paste previous button highlights the fields which are copied.
5. Data can also be copied and pasted and edits can be undone and redone.  As an example, press ctrl+c to copy the data for the hare, press ctrl+z to undo the paste from previous, and press ctrl+v to paste the data back in.
6. Move to the last file added to the image set, which is a picture of a bobcat.

For the bobcat

1. Enter the station ID, identification, and trigger.  Now that Carnassial knows about both cameras, pressing the up arrow will change the station autocompletion from DS12 2 to DS12 3.  The down arrow can be used to move the other direction within autocompletions.

All the keyboard shortcuts mentioned are listed in Carnassial's menus.

# Continue in Part II
[[Move on to part II|Tutorial-part-II]] to add files from another camera check and learn about some more analysis features.