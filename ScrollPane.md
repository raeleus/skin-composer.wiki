When you have content that can be of an unexpected size, it is a great idea to stick it into a ScrollPane. It automatically crops the content and adds scrollbars for panning. You can also use flick scrolling for a more mobile feel. 

# ScrollPaneStyle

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

The default settings of the ScrollPane are more akin to the behavior found on mobile apps. To make the ScrollPane more like traditional scroll panes in desktop apps, you'll want to disable a multitude of options. There are far too many options to modify, so it is suggested that you do some experimentation to make the best scroll suited to your needs.
```java
```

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

You can use ScrollPane for unorthodox uses such as a way to pan a map.
```java
```

# Further Steps

The following chapter, [07 - SelectBox](https://github.com/raeleus/skin-composer/wiki/SelectBox), implements elements from List and ScrollPane. You can also return to [the table of contents](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up:-Scene2D.UI-Tutorials).