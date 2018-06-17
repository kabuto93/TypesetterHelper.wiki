# Sections

## BASIC

### input
Name of the file to process. If left blank, you will be asked within the program.

### output
Either the name of a file(existing or otherwise) to write the output to or something to append to the input file name(e.g. "_out" would produce "input_out.txt")

### chapterlabel
The label used to define a chapter(e.g. "act"). Only used to prevent removal when checking for speaker text.

### perseriesconfig
The path to the config to use, leave blank if using default.

## ADVANCED

### splitchar
The character used to split the list of regex used to remove decorations.

### regex
A list of regex separated by "splitchar" used for removing decorations from the text(e.g. "V01 Ch05 Pg" and "=============================" from "V01 Ch05 Pg01============================="). For testing, I recommend pasting the script [on this site](https://regex101.com/) and creating your regex there. Anything that ends up highlighted should be removed. And make sure to note the order you list the regex could make a difference.

## FEATURES

### preprocess
Preprocesses file when true, passes if false

### decorations
Removes decorations when true, passes if false

### panels
Removes panel labels when true, passes if false

### nonlatin
Removes non-Latin style characters when true, passes if false

### speakers
Removes speaker labels when true, passes if false

### tildes
Truncates tildes when true, passes if false

### ellipses
Truncates ellipses when true, passes if false

### blanklines
Removes blank lines when true, passes if false

### inputisoutput
Outputs to input when true, uses output field if false