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

Why is there an unnecessary horizontal knob? You are beginning to see the complexity of working with ScrollPane. Call #validate() on widgets that need to recalculate their preferred width based on their children.
```java
scrollPane.validate();
```

Disabling these options is a simple operation. If you have content that requires dragging, you need to disable flick dragging. 

If you don't have enough content to exceed the bounds of the scrollpane, the scrollbars are not displayed. This proves to be a problem when you have content that changes in size. The width of the content will vary widly as it tries to accommodate adding and removing the scrollbar.

# Further Steps

The following chapter, [07 - SelectBox](https://github.com/raeleus/skin-composer/wiki/SelectBox), implements elements from List and ScrollPane. You can also return to [the table of contents](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up:-Scene2D.UI-Tutorials).