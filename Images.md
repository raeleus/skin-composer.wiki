Sometimes you just need to insert an image into your layout without expecting any interactivity with the user. The Image class is the answer for this. Image takes a Drawable and scales it according to the scaling strategy your select to fill the available space provided. This is great for title images and other static content.

# Image

Any sort of source image will work for our test. Be mindful that your image source is not too large or small for the target that you're intending to show the image. Otherwise you'll see hideous scaling effects.

## Creating an Image
Image requires a Drawable to function. Drawable is typically a TextureRegion from a TextureAtlas, but there are many special use drawables like [NinePatchDrawable](https://javadoc.io/static/com.badlogicgames.gdx/gdx/1.11.0/com/badlogic/gdx/scenes/scene2d/utils/NinePatchDrawable.html), [TenPatchDrawable](https://github.com/raeleus/TenPatch), [TiledDrawable](https://javadoc.io/static/com.badlogicgames.gdx/gdx/1.11.0/com/badlogic/gdx/scenes/scene2d/utils/TiledDrawable.html), etc.

```java
NinePatchDrawable drawable = new NinePatchDrawable(textureAtlas.createPatch("someRegionName"));
Image image = new Image(drawable);
```

If you're just pulling an image from your Skin, use the following constructor:

```java
Image image = new Image(skin, "someDrawableOrRegionName");
```

## Scaling

If your layout changes in any way, the image will scale accordingly. How it scales is determined by the Scaling strategy selected.
```java
image.setScaling(Scaling.fit);
```

### stretch, stretchX, stretchY
Stretch is the default Scaling strategy. It hideously transforms a normal image when the widget is resized. This is not recommended.

If you use an advanced drawable like NinePatchDrawable, you may actually want this functionality.

If you only want it to scale in one direction, use stretchX or stretchY

### none
This ensures that no matter what your image is not going to be scaled. This affects the minWidth and minHeight of the image. This is great for smaller images or parts of your interface that don't change.

### fit
Fit keeps the image scaled so that it will fit in the dimensions of the widget while maintaining its original aspect ratio. That means it's going to be smaller in one direction if the size of the widget is changed.

### contain
Contain is like fit, but it will not scale the image if its smaller than the target.

### fill
Fill keeps the image scaled so that it will fill the entire space of the widget while maintaining its original aspect ratio. That means that some of the image can be cropped off depending on the size of the widget.

### fillX, fillY

FillX is like fill, but will only make sure that horizontal space is filled. The rest of the image is cropped. FillY is the same for the vertical space.

## Alignment

You can further refine the appearance of your image by pairing an alignment to your scaling. Given enough space in your layout, you can control the placement of the drawable within the bounds.

```java
```

Of course if you use a Scaling like fill, you will not see any difference with the alignment you choose.

# Further Steps
Continue with [11 - Touchpads](https://github.com/raeleus/skin-composer/wiki/Touchpads) or return to [the table of contents](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up:-Scene2D.UI-Tutorials).