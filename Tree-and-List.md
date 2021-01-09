Using Trees and Lists is a great way to organize selectable data. List is usually used as an element of a SelectBox, however it can still be used on its own. Trees can organize data like an expandable file explorer.

# ListStyle
The "background" drawable is the box that contains the entire contents of the widget. Do not add too much padding here or your selections will look a little odd.  
![list](https://user-images.githubusercontent.com/12948924/103980151-296b9e00-5134-11eb-8540-5ee3acc32ef3.png)

Lists require a font to display their items. The user can click on any of the items to select it. To distinguish between selected and unselected items, set the "fontColorSelected" and "fontColorUnselected" color fields.  
![font](https://user-images.githubusercontent.com/12948924/103978722-f7a50800-5130-11eb-9613-aaed70c7de72.png)

Another way to make selected items stand out, you can specify a "selection" drawable. It could technically be a single pixel sized image that will be stretched, however you'll want to add some padding to your selection drawable if you find your text getting squished against the background. You can also add "over" and "down" drawables for when the user mouses over and clicks on these items.  
![selection](https://user-images.githubusercontent.com/12948924/103980076-05a85800-5134-11eb-9e06-df212e6b2c75.png)  
![padding-example](https://user-images.githubusercontent.com/12948924/104080683-52486d80-51de-11eb-912b-bb1f5a5dd527.png)

# List Layout
If you just need a simple list with a few text options, it's easy enough to use #setItems() to do so.
```java
List<String> list = new List(skin);
list.setItems(new String[] {"selection one", "selection two", "selection three"});
root.add(list);
```
![image](https://user-images.githubusercontent.com/12948924/104105842-f295a500-5265-11eb-9e9e-07393d385585.png)

List aligns to the left by default. There are times I like to set the alignment to the center especially if it's part of a SelectBox that is centered.
```java
list.setAlignment(Align.center);
```
![image](https://user-images.githubusercontent.com/12948924/104105661-84041780-5264-11eb-9793-c4842dd38c3c.png)

Little known fact: you can set a list to automatically select an entry as the user types the words. This requires the list to be clicked on or have keyboard focus assigned to it programmatically. Notice that you can completely type "aab" and selection will shift from "aaa" to "aab" appropriately.
```java
List<String> list = new List(skin);
list.setItems(new String[] {"aaa", "aab", "bbb", "ccc", "ddd"});
list.setTypeToSelect(true);
root.add(list);
stage.setKeyboardFocus(list);
```

List accepts any kind of object as the array of items, but only implements them as text via Object#toString(). You can't add drawables or widgets to a list and expect them to display inside the list.
```java
List list = new List(skin);
list.setItems(new Object[] {"string", new Label("label", skin), skin.getDrawable("button-normal")});
root.add(list);
```
![image](https://user-images.githubusercontent.com/12948924/104105878-486a4d00-5266-11eb-833d-f03379e646fd.png)

Having a List of a specific type can be very useful when you need to use the selected Object to do a task.
```java
final List<Drawable> list = new List(skin);
list.setItems(new Drawable[] {skin.getDrawable("checkbox"), skin.getDrawable("radio"), skin.getDrawable("button-normal")});
root.add(list);

root.row();
final Image image = new Image();
root.add(image).space(10);

list.addListener(new ChangeListener() {
    @Override
    public void changed(ChangeEvent event, Actor actor) {
        image.setDrawable(list.getSelected());
    }
});
```
![suAJByPHPn](https://user-images.githubusercontent.com/12948924/104106088-d1ce4f00-5267-11eb-8dbe-a42be5c93c50.gif)

# TreeStyle

# Tree Layout

# Further steps

Widgets often extend past the limited bounds of their parent and you need a way to contain them. Proceed with the next chapter, [06 - ScrollPane](https://github.com/raeleus/skin-composer/wiki/ScrollPane) or return to [the table of contents](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up:-Scene2D.UI-Tutorials).