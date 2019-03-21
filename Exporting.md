To use your UI skin in libGDX, you must export a JSON file.

# Exporting a Skin JSON

* Go to *File >> Export*
* Choose an export path
* Select options and click *Export*

*Generate texture atlas* is necessary in most circumstances. If you pack your own atlas separately, for example combining game elements and UI in the same texture, you can uncheck *Generate texture atlas*. Be sure to include all the drawables used by the skin.

*Copy font files* is needed in almost all circumstances to ensure that the font files (bitmap or TTF) are available at run time. Uncheck this if you do not want to override existing files in a folder.

*Export with simple names* is a feature from libGDX 1.9.9