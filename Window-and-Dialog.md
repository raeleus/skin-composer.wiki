# Window

Windows are just fancy Tables very much like other widgets in Scene2D. In fact, it's just a table added directly to the stage and given some extraas dfas Window emulates the typical window behavior of operating systems allowing you to create modal dialogs and draggable content.

## WindowStyle

### background

The background is the main drawable that controls the appearance of the widget. All of your content appears within the bounds of the background. The defined padding of the drawable is applied to the contentTable where the children will be applied. A strange quirk in the design of the class places special importance to the top padding. This defines the area that the titleTable will be placed.

Although background is optional, there aren't many practical uses without defining one. Having no background also disables some functionality.

###  titleFont

### titleFontColor

### stageBackground

## Creating a Window with no Title

## Adding a Close Button

## Don't use a Window if a Table will do

# Dialog

Dialog is a derivative of Window that gives you various helper methods to make pop up dialogs simple and easy to implement throughout your game. They use the same WindowStyle as Window does.

# Further Steps
Proceed with [13 - Advanced Layout](https://github.com/raeleus/skin-composer/wiki/Advanced-Layout) or return to [the table of contents](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up:-Scene2D.UI-Tutorials).