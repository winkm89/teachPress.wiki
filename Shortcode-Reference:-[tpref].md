## Description
Prints a reference list at the end of a text. Consider to use [tpcite](https://github.com/winkm89/teachPress/wiki/Shortcode-Reference:-%5Btpcite%5D) within the text to add a reference.

## Parameters
**author_name (optional)**
> (string) Defines the style of the author names. The possible styles are simple, old, last or initials. Default is simple.

```
Examples: If you have the name: Ludwig C. van der Vaart

The output is the following:

simple --> Ludwig C. van der Vaart

old --> Vaart, Ludwig C. van der

last --> van der Vaart, Ludwig

initials --> van der Vaart, Ludwig C

short --> van der Vaart LC
```

**editor_name (optional)**
> (string) Defines the style of the editor names. The possible styles are simple, old, last or initials. Default is initials. The usage is similar to author_name.

**author_separator** (optional) 
> (string) Sets the separator between different authors of a publication. The default is ";".

```
Example:
[tplist author_separator="," editor_separator=","]
```

**editor_separator** (optional) 
> (string) Sets the separator between different editors of a publication. The default is ";".

**date_format** 
> (string) The format for date; needed for the publication types: presentations, online; default is d.m.Y

**show_links** 
> (integer) Use links in the titles of the publication (1) or not (0). Default is 0.

## Examples
`[tpref]` 

`[tpref show_links="1"]`

## Changelog
* Since 6.0.0