# SelectBoxStyle
"scrollStyle" points to an existing [ScrollPane](https://github.com/raeleus/skin-composer/wiki/ScrollPane#scrollpanestyle) style and "listStyle" points to an existing [List](https://github.com/raeleus/skin-composer/wiki/Tree-and-List#liststyle) style. Make sure to follow those guides to make something acceptable for a SelectBox. Usually the List needs to not have a background. Apply the background to the ScrollPane so the scroll knob does not hang outside of it awkwardly.  
![image](https://user-images.githubusercontent.com/12948924/104821561-972d5f00-57f1-11eb-8b6d-a37a43e33c9c.png)

Make sure "font" matches the font style of your List or it will look disjointed. Setting a "fontColor" and "disabledFontColor" will color the text inside of the SelectBox only.

The main portion of the SelectBox is the "background". This is what the user clicks on and specifies the content area for the text. Specify the "backgroundOver", "backgroundOpen", and "backgroundDisabled" to represent the corresponding states. SelectBoxes usually have a symbol on the right to symbolize that that it has a list of content. This is often a triangle, ellipses, or two stacked triangles facing up and down.  
![select-box](https://user-images.githubusercontent.com/12948924/104851695-70cbfa00-58ab-11eb-96e0-141adba85674.png)
![select-box-over](https://user-images.githubusercontent.com/12948924/104851701-7d505280-58ab-11eb-8888-75d6df616c95.png)
![select-box-pressed](https://user-images.githubusercontent.com/12948924/104851705-850ff700-58ab-11eb-9f5a-d9094cf7f6b7.png)
![select-box](https://user-images.githubusercontent.com/12948924/104851790-eafc7e80-58ab-11eb-9c9f-2522af93f460.png)  
![image](https://user-images.githubusercontent.com/12948924/104852076-79bdcb00-58ad-11eb-8618-e86826f67bcb.png)  
![image](https://user-images.githubusercontent.com/12948924/104852060-60b51a00-58ad-11eb-820c-67e5a125cfe6.png)  
![image](https://user-images.githubusercontent.com/12948924/104852091-8cd09b00-58ad-11eb-9113-0cc9c725bf1a.png)

# SelectBox Layout
This is a simple SelectBox.
```java
SelectBox<String> selectBox = new SelectBox<>(skin);
selectBox.setItems(new String[] {"selection one", "selection two", "selection three"});
root.add(selectBox);
```
![3HBpNwGx0x](https://user-images.githubusercontent.com/12948924/104815728-207d6b00-57cb-11eb-8310-04bc3d8276a7.gif)

You can set the alignment of the text in the SelectBox. As every SelectBox contains a List, you should set the alignment of the List as well.
```java
SelectBox<String> selectBox = new SelectBox<>(skin);
selectBox.setItems(new String[] {"selection one", "selection two", "selection three"});
selectBox.setAlignment(Align.center);
selectBox.getList().setAlignment(Align.center);
root.add(selectBox);
```
![D2okl0JV7f](https://user-images.githubusercontent.com/12948924/104815635-a0ef9c00-57ca-11eb-9672-c261505dc75c.gif)

You can also change the settings of the ScrollPane that contains the List.
```java
selectBox.getScrollPane().setFadeScrollBars(true);
```

As with List, SelectBox accepts any kind of object as the array of items, but only implements them as text via Object#toString(). You can't add drawables or widgets to a SelectBox and expect them to display inside the list.
```java
SelectBox selectBox = new SelectBox<>(skin);
selectBox.setItems(new Object[] {"string", new Label("label", skin), skin.getDrawable("button-normal")});
root.add(selectBox);
```
![image](https://user-images.githubusercontent.com/12948924/104816587-06df2200-57d1-11eb-97a3-1b73637bb5bf.png)

Having a SelectBox of a specific type can be very useful when you need to use the selected Object to do a task.
```java
final SelectBox<Drawable> selectBox = new SelectBox(skin);
selectBox.setItems(new Drawable[] {skin.getDrawable("checkbox"), skin.getDrawable("radio"), skin.getDrawable("button-normal")});
root.add(selectBox);

root.row();
final Image image = new Image();
root.add(image).space(10);

selectBox.addListener(new ChangeListener() {
    @Override
    public void changed(ChangeEvent event, Actor actor) {
        image.setDrawable(selectBox.getSelected());
    }
});
```
![8tFZPn92sF](https://user-images.githubusercontent.com/12948924/104821138-b676bd00-57ee-11eb-8acd-2161e45e49dc.gif)

I use a special listener to apply a hand image when mousing over a widget. This class is compatible with the LWJGL3 backend.
```java
public class HandListener extends ClickListener {
    public HandListener() {
        super();
    }
    
    @Override
    public void exit(InputEvent event, float x, float y, int pointer, Actor toActor) {
        if (pointer == -1) {
            Gdx.graphics.setSystemCursor(Cursor.SystemCursor.Arrow);
        }
    }
    
    @Override
    public void enter(InputEvent event, float x, float y, int pointer, Actor fromActor) {
        if (!(event.getListenerActor() instanceof Disableable) || !((Disableable) event.getListenerActor()).isDisabled())
            Gdx.graphics.setSystemCursor(Cursor.SystemCursor.Hand);
    }
}
```

If you want to apply a listener like that with a SelectBox, you need to apply it to its child widget as well.
```java
HandListener handListener = new HandListener();
SelectBox<String> selectBox = new SelectBox<>(skin);
selectBox.setItems(new String[] {"selection one", "selection two", "selection three"});
selectBox.addListener(handListener);
selectBox.getList().addListener(handListener);
root.add(selectBox);
```
![fLJkr26jGu](https://user-images.githubusercontent.com/12948924/104821255-6ba97500-57ef-11eb-9150-90b074b567f9.gif)



# Further Steps
Giving the user some visual cue to how far they are in a sequence or allowing them to easily input a value within a range are important UI goals. See the next chapter, [08 - Progress Bar and Slider](https://github.com/raeleus/skin-composer/wiki/ProgressBar-and-Slider) or return to [the table of contents](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up:-Scene2D.UI-Tutorials).