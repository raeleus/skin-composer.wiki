# Scene2D Primer
In this tutorial, we are going to learn the basics of Scene2D, Skin, Drawable, and Table layout.

## Stage and Actor
A Stage holds all of the elements of our interface. With the analogy of a play at the theater, we will call these elements Actors. Each Actor takes a position on the stage as X and Y coordinates with position (0,0) being the bottom left corner of the stage. Every Actor has its own width, height, rotation, and other various properties. These properties can be changed during the course of your "play". We can actually implement this most basic usage of Scene2D as the framework for our entire game. However, most people use Scene2D for UI exclusively. Widgets, like TextButton for example, are built on top of the Actor. This can result in some confusion as you'll see down the line.

## Drawable
Widgets, like Button, Slider, ProgressBar and more, are largely composed of Drawable instances. Drawable is a kind of class that knows how to render itself onto the screen. The most basic of these is the TextureRegionDrawable which is just a static image loaded from a TextureAtlas. You can stretch this image to whatever size you need, but you'll notice that the edges start to get blurry. A better kind of Drawable is the NinePatchDrawable. This preserves the edge details as you manipulate it. There are many variations of Drawable to meet different needs.

## Style and Skin


## Stage Example
The following is an example