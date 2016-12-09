# Optional: Rename the Data File
The data you've entered is stored in a data file with a .ddb extension.  By default the data file has a name similar to the template (.tdb) file.  This works well enough when only one .tdb and .ddb are in use but can complicate tracking when multiple data files are in use.  To change the data file's name

1. Choose File -> Rename the data file...
2. Enter a new name and click the Okay button with alt+o.
![DS12 20160805FL Data file rename](https://github.com/CascadesCarnivoreProject/Carnassial-Images/blob/develop/Wiki/Tutorial/DS12%2020160805FL%20Data%20file%20rename.png)

# Optional: Change the Time Zone
By default, when an image set is created Carnassial assumes the cameras are set to the same time zone as the computer where Carnassial is running.  For most studies the cameras and computers are physically close enough to each other this is the case and it's also often the case that if the computers follow daylight savings time the cameras do as well, either because their firmware supports it or because they're serviced frequently enough the error between daylight savings changes and their clocks being updated is insignificant.  For geographically large studies or, more commonly, studies cameras using lack daylight savings support, this default can be changed.  In particular, when monitoring diel activity it's often convenient to set cameras to standard time as sunrise, sunset, and twilight calculators typically output standard time.  Standard time can also be convenient as it avoids the need to change clocks back and forth or apply corrections in Carnassial (Edit -> Adjust for daylight savings time...) to adjust data.

As an example,

1. Choose Options -> Advanced -> Image Set Options...
2. Change the time zone to one which does not have daylight savings, such as (UTC-08:00) Co-ordinated Universal Time-08 or another zone appropriate for your location.
3. Press alt+o for Okay.

The date/time of all new files added to the image set will now use this timezone and the associated UTC ([Coordinated Universal Time](https://en.wikipedia.org/wiki/Universal_Time)) offset will be displayed in the UtcOffset field.  If you make a mistake or need to change files' time zones Edit -> Set time zone... fixes things up.

