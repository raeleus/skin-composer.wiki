SplitPane and Horizontal/VerticalGroup are great ways to organize widgets. SplitPane allows the user to adjust the size of two widgets by dragging a border between the two. HorizontalGroup and VerticalGroup allow the user to add multiple child widgets one after the other in a line. It is most useful for allowing elements to wrap across a span.

# SplitPaneStyle
The "handle" drawable is the divider that users must click to make adjustments to the split value. Make sure to supply a handle with enough width to allow the user to mouse over it. 1 pixel width is not enough. A simple square that can stretch in a direction should be good enough. Use a 9patch or TenPatch to add detail.  
![splitpane](https://user-images.githubusercontent.com/12948924/105256251-3d52cf00-5b3a-11eb-813d-6d7c3e54c808.png)

SplitPane does not use a "default" style. Make sure to supply a "defaultHorizontal" and "defaultVertical" style if you plan to use both states of the widget. Horizontal means widgets on the left and right. Vertical means widgets on the top and bottom.  
![split-pane-horizontal](https://user-images.githubusercontent.com/12948924/105256511-bb16da80-5b3a-11eb-925d-7547f8eceb6b.png)
![split-pane-vertical](https://user-images.githubusercontent.com/12948924/105256537-c66a0600-5b3a-11eb-95cf-7b9bc63d6e1e.png)

# SplitPane Layout
This is a simple horizontal SplitPane that attaches two TextButtons. You can add any widget you desire into the two child slots.
```java
TextButton textButton1 = new TextButton("test1", skin);
TextButton textButton2 = new TextButton("test2", skin);
SplitPane splitPane = new SplitPane(textButton1, textButton2, false, skin);
root.add(splitPane).growX();
```
![qhUcyNz7bF](https://user-images.githubusercontent.com/12948924/105367546-66fd0c00-5bb5-11eb-8507-bec64eebe042.gif)

Notice that you can't actually make the widget smaller than the minWidth of the associated widgets. If that's important to you, stick them into ScrollPanes. ScrollPane has a minWidth of 0. This allows users to scroll the contents of the pane when you squish them beyond their minimum size.
```java
TextButton textButton1 = new TextButton("test1", skin);
ScrollPane scrollPane1 = new ScrollPane(textButton1, skin);
scrollPane1.setFadeScrollBars(false);
TextButton textButton2 = new TextButton("test2", skin);
ScrollPane scrollPane2 = new ScrollPane(textButton2, skin);
scrollPane2.setFadeScrollBars(false);
SplitPane splitPane = new SplitPane(scrollPane1, scrollPane2, false, skin);
root.add(splitPane).growX();
```
![X9Q8zi2S4N](https://user-images.githubusercontent.com/12948924/105369211-2f8f5f00-5bb7-11eb-8416-4c1d615ccd7c.gif)

If you don't care about allowing users to scroll the contents, you can just use Containers.
```java
TextButton textButton1 = new TextButton("test1", skin);
Container container1 = new Container(textButton1);
container1.fill().minWidth(0);
TextButton textButton2 = new TextButton("test2", skin);
Container container2 = new Container(textButton2);
container2.fill().minWidth(0);
SplitPane splitPane = new SplitPane(container1, container2, false, skin);
root.add(splitPane).growX();
```
![z1GOGJTg6J](https://user-images.githubusercontent.com/12948924/105373107-2bfdd700-5bbb-11eb-94ed-3dcf066353a0.gif)

You can set the initial split amount and the min/max. These are values from 0 to 1 with 1 being completely full.
```java
splitPane.setSplitAmount(.75f);
splitPane.setMinSplitAmount(.25f);
splitPane.setMaxSplitAmount(.75f);
```
![TbUyEfOAch](https://user-images.githubusercontent.com/12948924/105373779-e261bc00-5bbb-11eb-8d7b-efb233b41422.gif)

You can use an advanced listener to apply an arrow resize mouse icon. This is compatible with the LWJGL3 backend. If the widgets you use are not Touchable.enabled by default, make sure to set it.
```java
public class ResizeArrowListener extends DragListener {
    private boolean draggingCursor;
    private boolean vertical;
    
    public ResizeArrowListener(boolean vertical) {
        this.draggingCursor = false;
        this.vertical = vertical;
    }
    
    @Override
    public void exit(InputEvent event, float x, float y, int pointer,
                     Actor toActor) {
        if (!draggingCursor && event.getListenerActor().equals(event.getTarget())) {
            Gdx.graphics.setSystemCursor(Cursor.SystemCursor.Arrow);
        }
    }
    
    @Override
    public void enter(InputEvent event, float x, float y, int pointer,
                      Actor fromActor) {
        if (!draggingCursor && event.getListenerActor().equals(event.getTarget())) {
            if (vertical) {
                Gdx.graphics.setSystemCursor(Cursor.SystemCursor.VerticalResize);
            } else {
                Gdx.graphics.setSystemCursor(Cursor.SystemCursor.HorizontalResize);
            }
        }
    }
    
    @Override
    public void dragStop(InputEvent event, float x, float y, int pointer) {
        Gdx.graphics.setSystemCursor(Cursor.SystemCursor.Arrow);
        draggingCursor = false;
    }
    
    @Override
    public void dragStart(InputEvent event, float x, float y,
                          int pointer) {
        if (!draggingCursor && event.getListenerActor().equals(event.getTarget())) {
            if (vertical) {
                Gdx.graphics.setSystemCursor(Cursor.SystemCursor.VerticalResize);
            } else {
                Gdx.graphics.setSystemCursor(Cursor.SystemCursor.HorizontalResize);
            }
            draggingCursor = true;
        }
    }
}
```
```java
ResizeArrowListener resizeArrowListener = new ResizeArrowListener(false);
splitPane.addListener(resizeArrowListener);
```
![X5bzzIqbsu](https://user-images.githubusercontent.com/12948924/105428855-27f6a700-5c05-11eb-847c-50d889345bf3.gif)

# HorizontalGroup/VerticalGroup Layout
HorizontalGroup and VerticalGroup do not have a style at all because it is strictly used for layout very much like Table. But why would you want to use a HorizontalGroup instead of a Table? Horizontal group is a lot easier to add and remove elements to it. You don't have to think about rows or columns. You simply add actors to it.

![letter-a](https://user-images.githubusercontent.com/12948924/154196322-0564ab04-19b6-4154-b389-d569c5612651.png) ![letter-b](https://user-images.githubusercontent.com/12948924/154196324-8e16d519-7e33-4dbb-9325-367de293ff83.png) ![letter-c](https://user-images.githubusercontent.com/12948924/154196325-dc68b887-f673-4de5-904a-a27f762cc284.png) ![letter-d](https://user-images.githubusercontent.com/12948924/154196326-e34a2594-058d-4b1f-a94b-8d8e4734a27d.png)

```java
HorizontalGroup horizontalGroup = new HorizontalGroup();
table.add(horizontalGroup);

horizontalGroup.addActor(widgetA);
horizontalGroup.addActor(widgetB);
horizontalGroup.addActor(widgetC);
horizontalGroup.addActor(widgetD);
```

![image](https://user-images.githubusercontent.com/12948924/154196670-40579f27-2569-4ac4-934a-38d39b2a1685.png)

HorizontalGroups go from left to right. VerticalGroups go from top to bottom.

```java
VerticalGroup verticalGroup = new VerticalGroup();
table.add(verticalGroup);

verticalGroup.addActor(widgetA);
verticalGroup.addActor(widgetB);
verticalGroup.addActor(widgetC);
verticalGroup.addActor(widgetD);
```

![image](https://user-images.githubusercontent.com/12948924/154197184-4a8da181-5515-4a6c-9264-dbf8a7e1643f.png)

You can reverse the order of the elements by simply calling reverse().

```java
horizontalGroup.reverse();
```

![image](https://user-images.githubusercontent.com/12948924/154196905-e3e75954-69b9-4fd0-8deb-1feae25e1b43.png)

Notice that the width of each "cell" conforms to the minWidth of the widget in a HorizontalGroup. The same applies to the heights in a VerticalGroup.

![large](https://user-images.githubusercontent.com/12948924/154197620-c2dbad22-b809-46c5-8d6b-8abad2f5c356.png) ![medium](https://user-images.githubusercontent.com/12948924/154197617-b505e1fb-5d7a-41d5-9ef2-7cafeed2e135.png) ![small](https://user-images.githubusercontent.com/12948924/154197618-94ae973b-d045-4445-9949-d5beb04ff140.png)

```java
HorizontalGroup horizontalGroup = new HorizontalGroup();
table.add(horizontalGroup);

horizontalGroup.addActor(widgetLarge);
horizontalGroup.addActor(widgetMedium);
horizontalGroup.addActor(widgetSmall);
```

![image](https://user-images.githubusercontent.com/12948924/154198003-e96445f4-e791-47e0-901c-96e4a6bdf6e6.png)

When the HorizontalGroup/VerticalGroup fills a large space, you can set the alignment of the contents. Beware that HorizontalGroup defaults to Align.left.

```java
HorizontalGroup horizontalGroup = new HorizontalGroup();
table.add(horizontalGroup).grow();

horizontalGroup.addActor(widgetLarge);
horizontalGroup.addActor(widgetMedium);
horizontalGroup.addActor(widgetSmall);
horizontalGroup.align(Align.top);
```

![image](https://user-images.githubusercontent.com/12948924/154198692-f7990153-ffe1-4512-a1a6-1a9d155570c4.png)

```java
horizontalGroup.align(Align.bottom);
```

![image](https://user-images.githubusercontent.com/12948924/154199170-0cb0a8ea-3d96-4463-861c-be79b0771c4b.png)

Notice that each individual widget is not aligned. When your child widgets are not uniform size, you can set the row alignment of each child in the HorizontalGroup. It's important to know the difference between align() and rowAlign(). Set column alignment in VerticalGroup.

```java
horizontalGroup.align(Align.center);
horizontalGroup.rowAlign(Align.bottom);
```

![image](https://user-images.githubusercontent.com/12948924/154199557-de29d464-03e5-4d73-8f7f-7bb65334fe32.png)

If you want to stretch the widgets to make up the difference in size, you can use grow().

```java
horizontalGroup.grow();
```

![image](https://user-images.githubusercontent.com/12948924/154397796-d9cb9bda-6dae-4f8d-b947-7c3ada4bef10.png)

Given an abundance of child widgets, you'll eventually run out of room and exceed the available space of the stage.

```java
HorizontalGroup horizontalGroup = new HorizontalGroup();
table.add(horizontalGroup).grow();

horizontalGroup.addActor(widgetA);
horizontalGroup.addActor(widgetB);
horizontalGroup.addActor(widgetC);
horizontalGroup.addActor(widgetD);
horizontalGroup.addActor(widgetE);
horizontalGroup.addActor(widgetF);
horizontalGroup.addActor(widgetG);
horizontalGroup.addActor(widgetH);
horizontalGroup.addActor(widgetI);
horizontalGroup.addActor(widgetJ);
horizontalGroup.align(Align.center);
```

![image](https://user-images.githubusercontent.com/12948924/154200776-f9556af6-f455-4dd4-8a18-6f5b6f36f563.png)

You can set wrap so that the elements will flow to the next available row given the available space.

```java
horizontalGroup.wrap();
```

![image](https://user-images.githubusercontent.com/12948924/154201500-fee38084-9b86-4783-ba63-ec745b131356.png)

You can reverse the order of the rows or columns if you desire.

```java
horizontalGroup.wrapReverse();
```

![image](https://user-images.githubusercontent.com/12948924/154201674-2fa18b5a-6d31-4cbf-b923-fd0d11a01586.png)

Let's talk about spacing and padding now. Spacing is the distance between each individual widget. In the case of HorizontalGroup, it's the horizontal space between each element on a row.

```java
horizontalGroup.space(50);
```

![image](https://user-images.githubusercontent.com/12948924/154396374-2eab33d8-2660-4c59-b9f8-f8c775be5bc7.png)

Notice that it doesn't affect the vertical space between each row. To change that, you need to set the wrap space.

```java
horizontalGroup.wrapSpace(20);
```

![image](https://user-images.githubusercontent.com/12948924/154396709-ca7f1581-b76f-41f3-9fcf-b1ca9b4ae1dc.png)

Padding is the extra space around the entire HorizontalGroup/VerticalGroup. This may not seem intuitive because of how padding/spacing can be used with table cells.

```java
horizontalGroup.pad(50);
```

![image](https://user-images.githubusercontent.com/12948924/154397365-5fda13da-c1a9-4501-aca7-c3be3dcb507e.png)

```java
horizontalGroup.pad(150);
```

![image](https://user-images.githubusercontent.com/12948924/154397320-6e67124e-bf80-45db-8529-7abb29f9d280.png)

# Further Steps
Proceed with the next chapter, [10 - Images](https://github.com/raeleus/skin-composer/wiki/Images) or return to [the table of contents](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up:-Scene2D.UI-Tutorials).