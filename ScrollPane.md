When you have content that can be of an unexpected size, it is a great idea to stick it into a ScrollPane. It automatically crops the content and adds scrollbars for panning. You can also use flick scrolling for a more mobile feel. ScrollPane is also a component of SelectBox.

# ScrollPaneStyle
"background" is the drawable that will contain the entire widget. Usually this is not needed unless this ScrollPane is meant to be used with a SelectBox.  
![panel1](https://user-images.githubusercontent.com/12948924/104683721-5bd54800-56ac-11eb-8690-47254c16beff.png)

"corner" appears in the bottom-right corner of the widget if the knobs are specified. This is not commonly used or necessary.  
![scrollbar-corner](https://user-images.githubusercontent.com/12948924/104683664-3ba58900-56ac-11eb-89cf-53b2e480115c.png)

You need to specify the knobs if you want the user to able to click and drag the scroll bar on desktop. See "hScrollKnob" for horizontal scrolling and "vScrollKnob" for vertical scrolling.  
![horizontal-scrollbar-knob](https://user-images.githubusercontent.com/12948924/104683452-cafe6c80-56ab-11eb-91b4-4a87afdbfbe0.png)
![vertical-scrollbar-knob](https://user-images.githubusercontent.com/12948924/104683490-dce00f80-56ab-11eb-855a-e175ea13a5e5.png)

If you want to have a background for those knobs, specify "hScroll" and "vScroll"  
![horizontal-scrollbar](https://user-images.githubusercontent.com/12948924/104683537-f5e8c080-56ab-11eb-9f8d-8593d02d70a9.png)
![vertical-scrollbar](https://user-images.githubusercontent.com/12948924/104683511-e8cbd180-56ab-11eb-9352-753fc8ba5db6.png)

# ScrollPane Layout

Adding a ScrollPane is simple enough. A common mistake is forgetting to pass in a skin/style. The single argument constructor makes a basic ScrollPane with no visual knobs.
```java
Table table = new Table();
ScrollPane scrollPane = new ScrollPane(table, skin);
root.add(scrollPane);
```

You might wonder why you don't see the ScrollPane. By default, scrollbar fading and flick scrolling are enabled meaning that you have to flick the pane to actually see the bar. Also, you must have enough content to cause scrolling in the first place.
```java
Table table = new Table();
ScrollPane scrollPane = new ScrollPane(table, skin);
scrollPane.setFadeScrollBars(false);
scrollPane.setFlickScroll(false);
root.add(scrollPane);

for (int i = 0; i < 100; i++) {
    Label label = new Label("test " + i, skin);
    table.add(label);
    table.row();
}
```
![image](https://user-images.githubusercontent.com/12948924/104328902-2c9ebb00-54a1-11eb-8be6-715470616038.png)

Why is there an unnecessary horizontal knob? You are beginning to see the complexity of working with ScrollPane. Call #validate() on widgets that need to recalculate their preferred width based on their children. Do this after you have added your children.
```java
scrollPane.validate();
```
![image](https://user-images.githubusercontent.com/12948924/104329511-d4b48400-54a1-11eb-8c10-f2cf4e32fa09.png)

Often designers want to scroll the ScrollPane half way down the view (or to some other percentage). You have to validate the ScrollPane for this to work. When you create a widget, it essentially is created at size 0. Half of 0 is still 0, thus not panning the view at all. #validate() calculates the actual dimensions.
```java
scrollPane.validate();
scrollPane.setScrollPercentY(.5f);
scrollPane.updateVisualScroll(); //remove this line to animate the movement
```
![image](https://user-images.githubusercontent.com/12948924/104606367-8a174100-5634-11eb-9a1d-a89600defca8.png)

You may want to scroll to a specific position.
```java
TextButton scrollToButton = null;
for (int i = 0; i < 100; i++) {
    TextButton button = new TextButton("test " + i, skin);
    if (i == 30) scrollToButton = button;
    table.add(button);
    table.row();
}

scrollPane.validate();
scrollPane.scrollTo(0, scrollToButton.getY() - scrollToButton.getHeight() * .5f, 0, 0);
scrollPane.updateVisualScroll(); //remove this line to animate the movement
```
![image](https://user-images.githubusercontent.com/12948924/104681447-309c2a00-56a7-11eb-9747-c944fb8ee28d.png)

Sometimes you have a fancy knob that you don't want to stretch to match the visible area. This makes for a nice stylized handle.
```java
scrollPane.setVariableSizeKnobs(false);
```
![image](https://user-images.githubusercontent.com/12948924/104815884-55d68880-57cc-11eb-8e76-7c4b23b7882f.png)

You can use ScrollPane for unorthodox uses such as a way to pan a map. There are a multitude of options to test to achieve different effects.
```java
Image image = new Image(new Texture(Gdx.files.internal("map.jpg")));
ScrollPane scrollPane = new ScrollPane(image);
scrollPane.setOverscroll(false, false);
root.add(scrollPane);
```
![Eer9G4eNwC](https://user-images.githubusercontent.com/12948924/104682228-0c414d00-56a9-11eb-8638-791913528972.gif)

# Further Steps

The following chapter, [07 - SelectBox](https://github.com/raeleus/skin-composer/wiki/SelectBox), implements elements from List and ScrollPane. You can also return to [the table of contents](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up:-Scene2D.UI-Tutorials).