# Custom Widgets

libGDX's collection of widgets is rather limited when compared to the likes of Swing and JavaFX. However, Scene2D.UI is incredibly extensible to the point of the only limit being what you know how to draw. The process of creating customized widgets needs to be explained, however.

## Extending an existing Widget

The simplest way to create a custom widget is to extend a high level widget like Table or Button. Considering that you already know table layout, you can avoid learning Layout, WidgetGroup and all the trivialities of what makes Scene2D work in the background by adding onto one of these well-known widgets.

### Table

I often extend Table so that I can organize my UI into different class files. This differs from a single, monolithic class that sets the layout for everything in one go.

This makes rearranging large chunks of the interface easy.

In fact, you can use this technique to create a panel like design that the user can customize by pressing a few buttons.

### Button

### Style

## Creating a unique Widget

### Widget

stage, null parent indicates that it's not on the stage.

### Widget Group

### Layout

#### Invalidate/Validate

Adding/removing children calls invalidate.

### Transform

### Clipping

## Custom Drawables

## Skin loader

## Examples

Create an analog clock widget.

Create a circular widget that rotates.

Creating a custom drawable logo.

# Further Steps
Continue with [15 - Skin JSON](https://github.com/raeleus/skin-composer/wiki/Skin-JSON) or return to [the table of contents](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up:-Scene2D.UI-Tutorials).