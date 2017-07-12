Fields in a Carnassial file database (.ddb) are either standard fields, meaning they're ones Carnassial uses internally, or ones added to the template database (.tdb) which are specific to a particular project or study.  The template database is configured using the Template Editor which is included with Carnassial.

# Default Fields
* **File**: the name of the file.  Carnassial populates this standard field automatically.
* **RelativePath**: the path from the folder with the template (.tdb) to the file.  Carnassial populates this standard field automatically.
* **DateTime**: the date and time the image or video was taken.  For images Carnassial tries to get this from the EXIF information the camera (hopefully!) embeds and for videos it uses other strategies.  This is a complex topic with [[its own wiki page|Dates and Times]].
* **Delete?**: whether the image is tagged for deletion.  Carnassial uses this standard field to power the options for removing data and files under the Edit menu.

# Fields Commonly Added in Templates
* **Station**: a unique identifier for the camera placement the image is collected from.  This field is often used heavily in data analysis as knowing which camera saw what tends to be important.  Like all template defined fields Carnassial doesn't have any preferences about how it's structured but we use a convention of <site ID> <camera ID> in our work as we often place multiple cameras in some type of array at a site.
* **Identification**: an indicator of what the camera saw.  Listing common identifications in the Template Editor makes them available for autocompletion as soon files are added to an image set, saving analysis time.
* **Confidence**: how confident the analyst is in the identification.  Often it's convenient to default to high confidence as usually it's pretty clear what identification to put.
* **Comments**: whatever extra notes might be of interest.  For example, we use this to tag images of carnivores with prey items.
* **TriggerSource**: what caused the camera to collect the file.  Most often it's a motion trigger but it can be useful to distinguish timelapse images (Bushnell calls it field scan).
* **Survey**: a template defined field containing the name of the survey.  This is useful for keeping track of what came from where when working with data from multiple projects.  We set a default value in the template so it's just there for every file when data exported from Carnassial gets processed.

# USFS NRIS Fields
* **Age**: a template defined field corresponding to the USFS NRIS database's age field.  We default this to adult as most files which are retained after analysis are of mature critters or critters sufficiently grown as to be difficult to distinguish from fully adult.
* **GroupType**: a template defined field corresponding to the USFS NRIS database's group type field.  We default this to single minimize data entry as most observations are of just one critter.
* **Activity**: a template defined field corresponding to the USFS NRIS database's activity field.  We default this to unknown as, most of the time, it's not possible to rigorously determine the critter's intent and we like to use the n/a and other options for other purposes.