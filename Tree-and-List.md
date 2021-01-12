Using Trees and Lists is a great way to organize selectable data. List is usually used as an element of a SelectBox, however it can still be used on its own. Trees can organize data like an expandable file explorer.

# ListStyle
The "background" drawable is the box that contains the entire contents of the widget. Do not add too much padding here or your selections will look a little odd.  
![list](https://user-images.githubusercontent.com/12948924/103980151-296b9e00-5134-11eb-8540-5ee3acc32ef3.png)

Lists require a font to display their items. The user can click on any of the items to select it. To distinguish between selected and unselected items, set the "fontColorSelected" and "fontColorUnselected" color fields.  
![font](https://user-images.githubusercontent.com/12948924/103978722-f7a50800-5130-11eb-9613-aaed70c7de72.png)

Another way to make selected items stand out is to specify a "selection" drawable. It could technically be a single pixel sized image that will be stretched, however you'll want to add some padding to your selection drawable if you find your text getting squished against the background. You can also add "over" and "down" drawables for when the user mouses over and clicks on these items.  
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
The main purpose of the Tree widget is to expand and collapse data. To properly convey this, you need drawables as icons for the "plus" and "minus" fields. If you're trying to convey a file directory, for example, you'll use folder graphics to represent this. If it's a drop down bulleted list, simple arrows or plus/minus icons will be enough.  
![tree-plus](https://user-images.githubusercontent.com/12948924/104110800-f9d1a880-528f-11eb-9f9e-b1d4d7b02805.png)
![tree-minus](https://user-images.githubusercontent.com/12948924/104110802-0229e380-5290-11eb-8fdc-024c38a3e453.png)  
![tree-minus_00](https://user-images.githubusercontent.com/12948924/104110743-6f894480-528f-11eb-8fab-754a534efaa0.png)
![tree-minus-over_00](https://user-images.githubusercontent.com/12948924/104110751-79ab4300-528f-11eb-8320-3505610f1aba.png)  
![plus](https://user-images.githubusercontent.com/12948924/104110770-afe8c280-528f-11eb-9679-099803c64c32.png)
![minus](https://user-images.githubusercontent.com/12948924/104110774-b9722a80-528f-11eb-8d92-fd35676a7699.png)

You can also specify mouse-over variations with plusOver and minusOver.  
![tree-minus_13](https://user-images.githubusercontent.com/12948924/104110829-5c2aa900-5290-11eb-9761-b16dbf2b2358.png)
![tree-plus_13](https://user-images.githubusercontent.com/12948924/104110831-62208a00-5290-11eb-97f7-979b748686e8.png)

There are also fields for "background" and "over" if you want to add some style to each line. I don't find this incredibly useful unless you want the tree items to be selectable. In that case, make sure to fill something in for the "selection" field.  
![list](https://user-images.githubusercontent.com/12948924/104110955-cd1e9080-5291-11eb-9554-80bb23a37cba.png)
![list-selection](https://user-images.githubusercontent.com/12948924/104110962-d7d92580-5291-11eb-8ef8-7d680b17b079.png)

# Tree Layout

Implementing a Tree widget in your UI isn't exactly a straightforward process. You need to make a subclass of Tree.Node. Users must click the plus icon to expand that node's values.  
```java
@Override
public void create () {
    ...
    Tree tree = new Tree(skin);

    Label label = new Label("Folder", skin);
    BasicNode node = new BasicNode(label);

    label = new Label("child1", skin);
    BasicNode node1 = new BasicNode(label);
    node.add(node1);

    label = new Label("child2", skin);
    node1 = new BasicNode(label);
    node.add(node1);
    tree.add(node);

    label = new Label("Folder2", skin);
    node = new BasicNode(label);

    label = new Label("child1", skin);
    node1 = new BasicNode(label);
    node.add(node1);

    label = new Label("child2", skin);
    node1 = new BasicNode(label);
    node.add(node1);
    tree.add(node);
    root.add(tree);
    stage.addActor(root);
}

public static class BasicNode extends Tree.Node {
    public BasicNode(Actor actor) {
        super(actor);
    }
}
```
![image](https://user-images.githubusercontent.com/12948924/104268800-9f7c4780-5449-11eb-9949-e887b270cf37.png)

Why is Node so complicated? It is designed this way so that the generic type parameters don't need to be specified repeatedly. This can simplify your code tremendously.

```java
@Override
public void create () {
    ...
    Tree tree = new Tree(skin);
    
    TextNode node = new TextNode("Folder");
    
    TextNode node1 = new TextNode("child1");
    node.add(node1);
    
    node1 = new TextNode("child2");
    node.add(node1);
    tree.add(node);
    
    node = new TextNode("Folder2");
    
    node1 = new TextNode("child1");
    node.add(node1);
    
    node1 = new TextNode("child2");
    node.add(node1);
    tree.add(node);
    root.add(tree);
    stage.addActor(root);
}

public class TextNode extends Tree.Node<TextNode, String, Label> {
    public TextNode(String text) {
        super(new Label(text, skin));
        setValue(text);
    }
}
```

You can set the icon of a particular node.
```java
node1.setIcon(skin.getDrawable("icon"));
```
![image](https://user-images.githubusercontent.com/12948924/104323895-94520780-549b-11eb-83fc-f5a9b14a536b.png)

Tree has various options on spacing.
```java
tree.setIconSpacing(0, 10);
tree.setIndentSpacing(50);
tree.setYSpacing(10);
```
![image](https://user-images.githubusercontent.com/12948924/104324355-2e19b480-549c-11eb-9572-914207bf3421.png)

If you want your tree to have all nodes visible, you'll want to use Tree#expandAll(). Remember to use this after you define all your nodes or it will not work.
```java
tree.expandAll();
```

# Further steps

Widgets often extend past the limited bounds of their parent and you need a way to contain them. Proceed with the next chapter, [06 - ScrollPane](https://github.com/raeleus/skin-composer/wiki/ScrollPane) or return to [the table of contents](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up:-Scene2D.UI-Tutorials).