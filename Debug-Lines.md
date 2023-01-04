# What is Debug Mode?
The layout of widgets can often be very confusing with invisible padding and complex drawables where it's hard to tell where ones begins and another ends.

The solution to this is enabling debug for your widgets. This makes the edges of all actors (as defined by the stage) clear to see.

# Code example

Let's take a simple table layout with one child.

```java
Table table = new Table();
table.setSize(200, 200);
table.setPosition(100, 100);
stage.addActor(table);

Slider slider = new Slider(0, 100, 1, false, skin);
table.add(slider);
```

![image](https://user-images.githubusercontent.com/12948924/210471832-e340394f-0645-451d-95d0-cc645214d175.png)

Note that the table is manually sized and positioned for the purposes of this example. Normally you will use #setFillParent(true) on the table added directly to the stage.

To add debug to a specific widget, use setDebug() on that widget:

```java
slider.setDebug(true);
```
![image](https://user-images.githubusercontent.com/12948924/210472200-b9c7ff96-2888-4eea-980b-d4ab67d6b53a.png)

It is now clear that there is some empty space to the right of the slider because of the drawables used in the style.

You can add debug lines to the table as well:
```
table.setDebug(true);
```

![image](https://user-images.githubusercontent.com/12948924/210472821-47d05ef3-b5c6-4f20-a8ec-d8631d7ccbc2.png)

If you add some padding to the slider cell, you can see the empty space around it.

```java
root.add(slider).pad(20);
```

![image](https://user-images.githubusercontent.com/12948924/210473289-603baf73-9993-451b-ac7a-ba4a89714004.png)

And you can tell how alignment works within the bounds of the cell:

```java
root.add(slider).pad(20).expand().top();
```

![image](https://user-images.githubusercontent.com/12948924/210473635-c72386df-3c9e-41cb-868b-1151188e5789.png)

It would be tedious to have to setDebug for every single actor you add to your stage. Instead, you can call it for everything all at once:

```java
stage.setDebugAll(true);
```

If you just want to activate debug for a table and its children, do the following:
```java
table.setDebug(true, true);
```

# Debug colors explained

Individual widgets like sliders, groups, and images are drawn with the color green. This is actually a slightly transparent green: (0, 1, 0, 0, .85f).

![image](https://user-images.githubusercontent.com/12948924/210474540-c4bdb251-6ceb-4ccc-875c-22d2fbc8234e.png)

This is not the case for Table, which has it's own set of colors.

Blue (0, 0, 1, 1) is the color of the table itself and the padding/spacing of cells.

![image](https://user-images.githubusercontent.com/12948924/210474733-b82f600c-6ccf-4835-8516-99ff5352c0b7.png)

Each cell is colored red (1, 0, 0, 1).

![image](https://user-images.githubusercontent.com/12948924/210474804-a89a1640-80dd-41bc-81b9-b1cbf0a369a7.png)

Green is the color for the actor (0, 1, 0, 1).

![image](https://user-images.githubusercontent.com/12948924/210474924-4a98056e-8c0d-450e-a469-62639e19a2fe.png)

# When you shouldn't use debug mode

Debug mode can become a crutch for developers. Remember: if you can't tell where the edge of a widget is supposed to be, your players won't be able to either. If you activate debugAll every time you run your game, you'll never experience your menus like your players will. This can result in issues at release that you should have caught during testing. This should only be used as a visual aid to solve padding and alignment issues.

Debug should only be used sparingly. By developing your game menus without the lines activated, you will develop an intuition of where the lines should be. If a widget is not behaving as expected, activate the lines for that one widget alone. This way you can focus on the design of your menus and not have to deal with the clutter of lines everywhere.