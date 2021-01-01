Now that you are an [expert with layout](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up-00:-Scene2D-Primer), are you ready for a deep dive into Scene2D.UI Buttons? Learn about Buttons, ImageButtons, and TextButtons here!

# Basic Button
The Button is the foundation of any interactive user interface. You can get away with a simple menu composed entirely of buttons in most games. The Button class is a specific kind of button that has no text which reacts to user clicks. TextButton, ImageButton, and many other classes are derivative from this class.

## ButtonStyle
Buttons are largely composed of [Drawable](https://github.com/raeleus/skin-composer/wiki/Drawables) elements. The "up" state is the normal view of the button.  
![button](https://user-images.githubusercontent.com/12948924/103332166-e87dd600-4a1d-11eb-82a4-51b0da9c424a.png)

The "over" state is what the button looks like when the mouse is hovering over the button. This is optional, though it is highly recommended for Desktop and HTML5 backends. It is nearly meaningless on mobile platforms unless the user has a mouse attached. Notice the subtle, darker edge to the button. Use a technique of your choosing to illustrate the difference from the normal state.  
![button-over](https://user-images.githubusercontent.com/12948924/103332176-f7648880-4a1d-11eb-8089-607d40c74e90.png)

The "down" state describes how the button looks like when it's pressed. This is optional, though there isn't much reason to not support this state. This example is darker and looks like it's pressed in to sell the appearance.  
![button-pressed](https://user-images.githubusercontent.com/12948924/103332359-7954b180-4a1e-11eb-85a7-6fa3d39137e4.png)

The "disabled" state isn't always necessary, especially if you don't plan on ever disabling the button in game. When it's important to denote that the button cannot be touched, you can make it slightly transparent, washed out, or darker. See [Tinted Drawables](https://github.com/raeleus/skin-composer/wiki/Drawables#tinted-drawables).  
![button-disabled](https://user-images.githubusercontent.com/12948924/103332491-f97b1700-4a1e-11eb-945a-2b6634fbbd1d.png)

"pressedOffsetX" and the like will appear to not do anything. This actually affects the contents of the button, which is more important for other kinds of buttons. See [TextButton](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up-01:-Buttons#textbutton) for example.

### Toggle Button
A normal button does not have any value for "checked" or "checkedOver". If you want the button to stay depressed after it's clicked on, you usually set the "checked" state to the same drawable as your "pressed" state.  
![button-pressed](https://user-images.githubusercontent.com/12948924/103332359-7954b180-4a1e-11eb-85a7-6fa3d39137e4.png)  

For extra flair, you can have a "checkedOver" state which is just a slight variation.  
![button-pressed-over](https://user-images.githubusercontent.com/12948924/103333231-0d744800-4a22-11eb-9c0d-2ce41d104f75.png)

You can use this technique to make a switch button that shifts from yes to no, or on to off.  
![on](https://user-images.githubusercontent.com/12948924/103333950-a310d700-4a24-11eb-960d-11da6b5f5d58.png)
![off](https://user-images.githubusercontent.com/12948924/103333978-bcb21e80-4a24-11eb-90c8-ef2b42bdbd31.png)

### Making the Button Attractive
The human brain is easily fooled by UI elements. Even though monitors only display two dimensions, we have trained ourselves to see buttons as having "depth" whenever they have a drop shadow. This signals to the user that this element should be clicked on. Often times this is further conveyed with an imaginary light source from above, causing a kind of highlight or gradient. Making the button actually move through the pseudo-3D space sells the effect even more.  
![sunlight](https://user-images.githubusercontent.com/12948924/103334936-35ff4080-4a28-11eb-9539-eb6115480401.png)

Round corners are a sophisticated kind of polish. They are more friendly to users, though it depends on the theme your are going for. If you have a futuristic action game, you might want buttons with sharp corners for an aggressive feel. Kids' games might want round, soft buttons.  
![button](https://user-images.githubusercontent.com/12948924/103335271-5b407e80-4a29-11eb-8b3b-a2173b2322c2.png)
![button](https://user-images.githubusercontent.com/12948924/103335172-13b9f280-4a29-11eb-95ab-cabac08766b4.png)

Any kind of button needs to adapt to different sizes. These buttons with rounded corners or lined edges need to be [NinePatchDrawables](https://github.com/raeleus/skin-composer/wiki/Nine-Patches)  
![label 9](https://user-images.githubusercontent.com/12948924/103335586-31d42280-4a2a-11eb-82c8-420fe66d2f60.png)

Animating a button is possible with the [TenPatchDrawable](https://github.com/raeleus/skin-composer/wiki/Ten-Patches) class. Although animation takes added finesse, it really takes your UI to another level. See the [Shimmer UI example](https://ray3k.wordpress.com/shimmer-ui-skin-for-scene2d-ui/)  
![shimmer](https://user-images.githubusercontent.com/12948924/103336127-fe929300-4a2b-11eb-9b9f-2f817c5de415.gif)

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
![music](https://user-images.githubusercontent.com/12948924/103335470-db66e400-4a29-11eb-8427-a580e9e8d9b3.png)

## ChangeListener
In order for a button to actually do something when you press it, you need to use a ChangeListener. ChangeListener is a common type of listener used throughout Scene2D.UI that is triggered when a widget is interacted with. Do not use a ClickListener for this purpose unless you like making puppies cry. ClickListener does not respect the disabled state of buttons.

```java
Button button = new Button(skin);
root.add(button);
button.addListener(new ChangeListener() {
    @Override
    public void changed(ChangeEvent event, Actor actor) {
        System.out.println("Hey, you clicked me!");
    }
});

```

## Button is a Table
An underrepresented feature of Button is the fact that every Button is a Table. By extending Table, Button allows you to add anything you want in it. This gives you some flexibility in your design if you're making a kind of custom widget. These can be labels or images, for instance. When the convenience of TextButton and ImageButton limit you, you should turn to this technique.

```java
Button button = new Button(skin);
root.add(button);

Label label = new Label("First line", skin);
button.add(label);

button.row();
label = new Label("Second line", skin);
button.add(label);
```
![image](https://user-images.githubusercontent.com/12948924/103391676-7bc31400-4acf-11eb-9b78-a9c096a0d8a4.png)

# TextButton
TextButtons are composed of a basic button and a Label. Color is used to change the appearance of the text as the button is hovered over or pressed.

## TextButtonStyle
Create a basic font that is primarily white and set that as your "font" value. Change "fontColor" to tint the font to its normal color. "downFontColor" is the color when the button is pressed. "overFontColor" is the text color when the button is hovered over. You can even set checked color variants. I usually set "disabledFontColor" to a grey or slightly transparent color.  
![image](https://user-images.githubusercontent.com/12948924/103393923-3d7f2200-4ada-11eb-938c-c700ad30ffad.png)

You can use the same techniques you learned above regarding ButtonStyle for the drawables in your TextButtonStyle. Keep in mind if you use a pseudo-3D approach, you have to adjust the content padding of your nine patch or set the "pressedOffsetY" to make it appear that your text has moved down with the button.  
![MIC6IHQT0y](https://user-images.githubusercontent.com/12948924/103393958-859e4480-4ada-11eb-87d1-54cd84c20874.gif)

# ImageButton and ImageTextButton
ImageButton is just like a Button, but it has an image inside. You can use these as a kind of icon button if you want. The advantage is that you can set the style to automatically change the image's appearance along with a background. Don't confuse the fields for the background ("up", "down", "over", etc.) for the image fields ("imageUp", "imageDown", "imageOver", etc.)  
![image](https://user-images.githubusercontent.com/12948924/103394319-a4053f80-4adc-11eb-85d0-52d9c8cc7b74.png)

ImageTextButton combines the features of the TextButton and ImageButton. I often overlook this class because I would prefer to have more control over the layout of the images and text. See the articles on Image and Label.

# Further Steps
Now that you've practiced with Button, you'll find that the rest of the UI widgets are pretty straightforward to deal with. All involve some combination of Colors, Drawables, and Fonts for the most part. It's the nuances of the code and design that set them apart. Continue with chapter [02 Checkboxes and Radio Buttons](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up-02:-CheckBoxes,-Radio-Buttons,-and-ButtonGroups) or return to [the table of contents](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up:-Scene2D.UI-Tutorials).