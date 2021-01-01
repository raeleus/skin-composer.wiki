CheckBox actually inherits from [TextButton](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up-01:-Buttons), so you can apply the techniques from the [previous tutorial](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up-01:-Buttons) to these widgets. In fact, CheckBox behaves almost exactly like ImageTextButton, making the class redundant. Nevertheless, some checkbox techniques can be learned in this space.

# CheckboxStyle
Unselected checkboxes usually have an empty square followed by text. "checkboxOff" is the drawable for the empty box.  
![checkbox](https://user-images.githubusercontent.com/12948924/103441178-fb043500-4c00-11eb-9dfa-f763eab3e021.png)

"font" is the font you wish to use for the text. As with TextButton, you can color the font based on the state with "fontColor", "downFontColor", and the like.

When the checkbox is selected, it usually has a tick mark in it. This can be a check mark, an "x", a square, or whatever fits your fancy. Set this Drawable as your "checkboxOn" value.  
![checkbox-pressed](https://user-images.githubusercontent.com/12948924/103441196-1bcc8a80-4c01-11eb-8aa2-2c275c3e9658.png)

Similarly, set the "checkboxOver", "checkboxOnOver", "checkboxOnDisabled", and "checkboxOffDisabled" fields to their corresponding values.  
![checkbox-over](https://user-images.githubusercontent.com/12948924/103441214-43bbee00-4c01-11eb-8a8a-0f60542124d9.png)
![checkbox-pressed-over](https://user-images.githubusercontent.com/12948924/103441220-5504fa80-4c01-11eb-89cf-e010b7001166.png)



## Radio Buttons

Radio buttons are merely checkboxes with circular images instead of square ones. Some UI toolkits want to make a distinction between the two, but there doesn't have to be. I believe the call for a RadioButton class is a pointless one.

# Button Groups
But how do you get the _behavior_ of a radio button if you don't have a RadioButton class? Usually you can only select one radio in a group of radio buttons. The simple answer is the ButtonGroup. ButtonGroup can collect any assortment of buttons and apply rules to them.

# Further Steps
A major component to the interactive UI widgets you've learned is text, but what if you only wanted to display some basic information? Continue with [03  Labels and TextTooltips](https://github.com/raeleus/skin-composer/wiki/Labels-and-TextTooltips) or return to [the table of contents](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up:-Scene2D.UI-Tutorials).