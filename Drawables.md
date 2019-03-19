Drawables are the core of widget styles. These are usually basic PNG images, however they can be nine-patches, tinted/tiled variants, or completely generated from code. The Drawables dialog manages all of these.

# Importing PNG Files

Existing images and nine-patches can be imported directly into the editor. To create nine-patches, see the [guide on the Nine-Patch Editor](https://github.com/raeleus/skin-composer/wiki/Nine-Patches).

* Go to *Project >> Drawables*
* Click *Add*
* Select an image file or nine-patch file

The drawable will be listed in the catalog. Alternatively, you can drag and drop images from the OS directly into the Drawables window.

# Working with the Catalog

The catalog lists all of the drawables for the current skin. This list can be sorted to make finding specific drawables easier. Click the *Sort* select box to sort by alphabetical, reverse alphabetical, oldest modified date, or newest modified date.

Another way to find a specific drawable is to enable a filter. Click the filter button on the top left. You can disable specific types of drawables or use a name search. Use a [regular expression](https://www.rexegg.com/regex-quickstart.html) for even more precise control. Click *Apply*. A quicker way to apply a filter is to just start typing while viewing the catalog. To disable, click the filter button and select *Disable*.

# Choosing a Drawable Type

Basic images are limited in that they don't stretch very well.

## Nine-Patches

See the [guide on the Nine-Patch Editor](https://github.com/raeleus/skin-composer/wiki/Nine-Patches). Nine-Patches have the advantage of being stretched without distortion. This is ideal for buttons and similar widgets.

## Tinted Drawables

Tinted drawables are colored versions of normal drawables or nine-patches. Add a drawable like normal, then click the color wheel on the drawable to make a tinted version. You'll be prompted to select a color from the color picker. You can also click on the color swatches button to select a color from the Colors dialog instead. Any modification to the original color will be reflected with the tinted drawable.

## Tiled Drawables

