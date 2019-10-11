Are you ready for a deep dive into Scene2D.UI Buttons? You can follow along by opening Skin Composer and importing the [Clean Crispy UI](https://ray3k.wordpress.com/clean-crispy-ui-skin-for-libgdx/) or you can draw your own images.

# Basic Button
The Button is the foundation of any interactive user interface. You can get away with a simple menu composed entirely of buttons in most games. The Button class is a specific kind of button that has no text which reacts to user clicks. TextButton, ImageButton, and many other classes are derivative from this class.

## ButtonStyle
Buttons are largely composed of [Drawable](https://github.com/raeleus/skin-composer/wiki/Drawables) elements. The "up" state is the normal view of the button.

The "over" state is what the button looks like when the mouse is hovering over the button. This is optional, though it is highly recommended for Desktop and HTML5 backends. It is nearly meaningless on mobile platforms unless the user has a mouse attached. Notice the subtle, darker edge to the button.

The "down" state describes how the button looks like when it's pressed. This is optional, though there isn't much reason not to support this state. The example is darker and looks like it's pressed in to sell the appearance.

The "disabled" state isn't always supported, especially if you don't plan on disabling the button. When it's important to denote that the button cannot be activated, you can make it slightly transparent, washed out, or darker. See [Tinted Drawables](https://github.com/raeleus/skin-composer/wiki/Drawables#tinted-drawables).

"pressedOffsetX" and the like will appear to not do anything. This actually affects the contents of the button, which is more important for other kinds of buttons.

### Toggle Button
A normal button does not have any value for "checked" or "checkedOver". If you want the button to stay depressed after it's clicked on, you usually set the "checked" state to the same drawable as your "pressed" state. For extra flair, you can have a "checkedOver" state which is just a slight variation.

### Making the Button Attractive


### Focused
### Disabled
## Icon Button
## Button is a Table
## ChangeListener
# TextButton
## TextButtonStyle
### Pseudo 3D Appearance
### Fonts
# ImageButton and ImageTextButton
## ImageButtonStyle
## ImageTextButtonStyle
### Switch Button