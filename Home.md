# What Does it Do?
Typesetter Helper formats text files to better be able to typeset from them. Its current features are:

### Preprocessing text
* Removes …(ellipsis) and replaces with ...(three periods)
* Removes ’, ‘, 『, 』, ﹃, ﹄, 〈, 〉 and replaces with '
* Removes “, ”, 「, 」, ﹁, ﹂, 《, 》 and replaces with "

### Remove decorations
* Removes decorations(e.g. "V01 Ch05 Pg" and "=============================" from "V01 Ch05 Pg01=============================")

### Remove panel labels
* Removes panel label lines

### Remove non-Latin style characters
* Removes lines containing Asian characters
* Keeps lines containing punctuation, Latin alphabet characters+variations with diacritics, and numbers.

### Remove speaker labels
* Removes speaker labels(e.g. the "Bob: " from "Bob: Hello!")
* Keeps SFX labels
* Ask for user validation if the label has more than one space in it. This helps prevent cases like "I have only one condition: die" removing "I have only one condition:"

### Truncate tildes
* Truncates multiple tildes to single ones

### Truncate ellipses
* Truncates multiple ellipses(as three periods) to single ones

### Remove blank lines
* Removes blank lines from file