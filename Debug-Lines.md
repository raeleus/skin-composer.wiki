# What is Debug Mode?
The layout of widgets can often be very confusing with invisible padding and complex drawables where it's hard to tell where ones begins and another ends.

The solution to this is enabling debug for your widgets. This makes the edges of all actors (as defined by the stage) clear to see.

# Code example

Let's take a simple table layout with one child.

```java
Table root = new Table();
root.setSize(200, 200);
root.setPosition(100, 100);
stage.addActor(root);

Slider slider = new Slider(0, 100, 1, false, skin);
root.add(slider);
```

# Debug colors explained

Individual widgets like sliders, groups, and images are drawn with the color green.

This is not the case for Table, which has it's own set of colors.

Blue is the color of the table itself.

Each cell is colored red.

Green is the color for the actor.

This makes more sense when you're using a table with padding vs spacing.

# Why you shouldn't use debug mode

Debug mode can become a crutch for developers. Remember: if you can't tell where the edge of a widget is supposed to be, your players won't be able to either. If you activate debugAll every time you run your game, you'll never experience your menus like your players will. This can result in issues at release that you should have caught during testing.

Debug should only be used sparingly. By developing your game menus without the lines activated, you will develop an intuition of where the lines should be. If a widget is not behaving as expected, activate the lines for that one widget alone. This way you can focus on the design of your menus and not have to deal with the clutter of lines everywhere.