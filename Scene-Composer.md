# About

Scene Composer is a great way to prototype your Scene2D layouts and see your Skin in action. It is a WYSIWYG editor that can export JSON or Java files to be loaded directly in your game. The layout saves with your Skin Composer project so you can continue where you left off at any time.

# How to design a scene

First you must develop a Skin that implements all the widgets you plan to use in your layout. You can't use a widget if it doesn't have a valid style. Do this how you would usually develop a Skin in Scene Composer.

Go to Project >> Scene Composer. In the "Properties" area, click "Add Table". Select a Table size of your choosing. You can set the properties of the Table by clicking each button and modifying the options.

Selecting a cell can be done in one of two ways. The path listed at the bottom of the window is a snapshot of where you are at in the Actor tree. You can click "Select Child" and click a cell to modify that cell. The alternative is to click the preview area at the top to select a cell. Boxes are drawn around each selectable child. Click one of the cells to select it.

With a cell selected, you have a number of layout options available. Please consult the [libGDX wiki](https://github.com/libgdx/libgdx/wiki/Scene2d.ui) on these details. These options largely correlate to what is available

# Next step