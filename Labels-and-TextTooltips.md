Labels make working with fonts easier within your UI's. They give you options for color, alignment, and wrapping. These are great for simple text in your menus or for stylized titles. You can extend the functionality of a simple label via the TypingLabel third party library.

# LabelStyle

Labels take a [BitmapFont](https://github.com/raeleus/skin-composer/wiki/Fonts) and an optional Color and background [Drawable](https://github.com/raeleus/skin-composer/wiki/Drawables). For your basic labels, design your font with a white fill. This way you can tint the label via a style or through code. Background is seldom used, however consider using it if you want a label to stand out like a special heading.

Choose a color for your style and make a new style for every predetermined color you wish to use. Or, you can leave the color field blank. This allows you to dynamically color the label via the color syntax as seen below.

# Label Layout

Don't confuse label alignment with cell alignment. These features will work in tandem to achieve different effects. For example, the cell is aligned to the right.

Now the text is aligned to the right.

To use multiple colors in the same label, use the color syntax in the String text.

# TypingLabel

TypingLabel lets you achieve animated effects while keeping the same functionality as