SplitPane and Horizontal/VerticalGroup are great ways to organize widgets. SplitPane allows the user to adjust the size of two widgets by dragging a border between the two. HorizontalGroup and VerticalGroup allow the user to add multiple child widgets one after the other in a line. It is most useful for allowing elements to wrap across a span.

# SplitPaneStyle
SplitPane does not use a "default" style. Make sure to supply a "defaultHorizontal" and "defaultVertical" style if you plan to use both states of the widget.

# SplitPane Layout


# HorizontalGroup/VerticalGroup Layout
HorizontalGroup and VerticalGroup do not have a style at all because it is strictly used for layout very much like Table.

Why would you want to use a HorizontalGroup instead of a Table? It's easier to add and remove elements to it.

You can also use it to automatically wrap its children to the next row if elements overflow the available width.

# Further Steps
Proceed with the next chapter, [10 - Images](https://github.com/raeleus/skin-composer/wiki/Images) or return to [the table of contents](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up:-Scene2D.UI-Tutorials).