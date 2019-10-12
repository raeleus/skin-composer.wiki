CheckBox actually inherits from [Button](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up-01:-Buttons), so you can apply the techniques from the previous tutorial to these widgets. However, most checkboxes do not have a background. Another note is that CheckBox behaves almost exactly like ImageTextButton, making the class redundant. Nevertheless, some checkbox techniques can be learned in this space.

#CheckboxStyle
Unselected checkboxes usually have an empty square followed by text. "checkboxOff" is the drawable for the empty box.

"font" is the font you wish to use for the text. As in TextButton, you can color the font based on the state with "fontColor", "downFontColor", and the like.

When the checkbox is selected, it usually has a tick mark in it. This can be a check mark, an "x", a square, or whatever fits your fancy. Set this Drawable as your "checkboxOn" value.

#Button Groups