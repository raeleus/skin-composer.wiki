SplitPane and Horizontal/VerticalGroup are great ways to organize widgets. SplitPane allows the user to adjust the size of two widgets by dragging a border between the two. HorizontalGroup and VerticalGroup allow the user to add multiple child widgets one after the other in a line. It is most useful for allowing elements to wrap across a span.

# SplitPaneStyle
The "handle" drawable is the divider that users must click to make adjustments to the split value. Make sure to supply a handle with enough width to allow the user to mouse over it. 1 pixel width is not enough. A simple square that can stretch in a direction should be good enough. Use a 9patch or TenPatch to add detail.  
![splitpane](https://user-images.githubusercontent.com/12948924/105256251-3d52cf00-5b3a-11eb-813d-6d7c3e54c808.png)

SplitPane does not use a "default" style. Make sure to supply a "defaultHorizontal" and "defaultVertical" style if you plan to use both states of the widget. Horizontal means widgets on the left and right. Vertical means widgets on the top and bottom.  
![split-pane-horizontal](https://user-images.githubusercontent.com/12948924/105256511-bb16da80-5b3a-11eb-925d-7547f8eceb6b.png)
![split-pane-vertical](https://user-images.githubusercontent.com/12948924/105256537-c66a0600-5b3a-11eb-95cf-7b9bc63d6e1e.png)

# SplitPane Layout


# HorizontalGroup/VerticalGroup Layout
HorizontalGroup and VerticalGroup do not have a style at all because it is strictly used for layout very much like Table.

Why would you want to use a HorizontalGroup instead of a Table? It's easier to add and remove elements to it.

You can also use it to automatically wrap its children to the next row if elements overflow the available width.

# Further Steps
Proceed with the next chapter, [10 - Images](https://github.com/raeleus/skin-composer/wiki/Images) or return to [the table of contents](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up:-Scene2D.UI-Tutorials).