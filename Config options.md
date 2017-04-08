The configuration file is located in the program folder within the ImageJ plugins folder. For example:


```
#!text

C:\Program Files\ImageJ\plugins\Nuclear_Morphology_Analysis\config.ini
```

The following options can be set:

Key        | Allowed Values | Effect
-----------| ---------------|--------------
DEFAULT_DIR| *directory*    | Sets the default folder for exporting data
DEFAULT_IMAGE_SCALE | A number | Sets the default scale for converting pixels to microns
DEFAULT_COLOUR_SWATCH | REGULAR_SWATCH<br>ACCESSIBLE_SWATCH | Sets the default colouring of datasets and segments
FILL_CONSENSUS | true<br>false | Sets the default value for the 'Fill consensus' checkbox in options 
DEFAULT_DISPLAY_SCALE | PIXELS<br>MICRONS | Sets the default scale to display charts
USE_ANTIALIASING | true<br>false | Sets the default value for the 'Use anti-aliasing' checkbox in options