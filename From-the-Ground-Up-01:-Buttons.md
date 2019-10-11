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
A normal button does not have any value for "checked" or "checkedOver". If you want the button to stay depressed after it's clicked on, you usually set the "checked" state to the same drawable as your "pressed" state.

For extra flair, you can have a "checkedOver" state which is just a slight variation.

### Making the Button Attractive
The human brain is easily fooled by UI elements. Even though monitors only display two dimensions, we have trained ourselves to see buttons as having "depth" whenever they have a drop shadow. This signals to the user that this element should be clicked on. Often times this is further conveyed with an imaginary light source from above, causing a kind of highlight or gradient. Making the button actually move through the pseudo-3D space sells the effect even more.

Round corners are a sophisticated kind of polish. They are more friendly to users, though it depends on the theme your are going for. If you have a futuristic action game, you might want buttons with sharp corners for an aggressive feel. Kids' games might want round, soft buttons.

Any kind of button needs to adapt to different sizes. These buttons with rounded corners or lined edges need to be [NinePatchDrawables](https://github.com/raeleus/skin-composer/wiki/Nine-Patches)

Animating a button is possible with the [TenPatchDrawable](https://github.com/raeleus/skin-composer/wiki/Ten-Patches) class. Although animation takes added finesse, it really takes your UI to another level.

### Focused
From libGDX version 1.9.9, a new feature is the "focused" state. With some added logic, you can make your buttons react to keyboard or controller input instead of just the mouse.

```java
if (Gdx.input.isKeyJustPressed(Input.Keys.TAB)) {
     stage.setKeyboardFocus(theNextButtonToBeHighlighted);
}
```

A full example is available with the [Shadow Walker UI](https://github.com/raeleus/Shadow-Walker-UI) skin.

### Icon Button
Because Button has no text or content, it's typically used as a kind of icon button. Use common symbols to represent functions like "mute audio" or "close the window". These don't necessarily need to scale, so regular TextureRegionDrawables are fine for this use.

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