Sometimes you just need to insert an image into your layout without expecting any interactivity with the user. The Image class is the answer for this. Image takes a Drawable and scales it according to the scaling strategy your select to fill the available space provided. This is great for title images and other static content.

# Image

Any sort of source image will work for our test. Be mindful that your image source is not too large or small for the target that you're intending to show the image. Otherwise you'll see hideous scaling effects.

![tiger](https://user-images.githubusercontent.com/12948924/183670293-db2a4575-6000-4b82-8d54-a6d0dc95a94b.jpg)

## Creating an Image
Image requires a Drawable to function. Drawable is typically a TextureRegion from a TextureAtlas, but there are many special use drawables like [NinePatchDrawable](https://javadoc.io/static/com.badlogicgames.gdx/gdx/1.11.0/com/badlogic/gdx/scenes/scene2d/utils/NinePatchDrawable.html), [TenPatchDrawable](https://github.com/raeleus/TenPatch), [TiledDrawable](https://javadoc.io/static/com.badlogicgames.gdx/gdx/1.11.0/com/badlogic/gdx/scenes/scene2d/utils/TiledDrawable.html), etc.

```java
TextureRegionDrawable drawable = new TextureRegionDrawable(new Texture(Gdx.files.internal("tiger.jpg")));
Image image = new Image(drawable);
table.add(image);
```

There are many helper constructors that will create the drawable for you. For example, you can include the image directly as a texture from your assets:

```java
Image image = new Image(new Texture(Gdx.files.internal("tiger.jpg")));
table.add(image);
```

If you're just pulling an image from your Skin, use the following constructor:

```java
Image image = new Image(skin, "someDrawableOrRegionName");
table.add(image);
```

## Scaling

If your layout changes in any way, the image will scale accordingly. How it scales is determined by the Scaling strategy selected.
```java
image.setScaling(Scaling.fit);
```

### stretch, stretchX, stretchY
Stretch is the default Scaling strategy. It hideously transforms a normal image when the widget is resized. This is not recommended.

```java
image.setScaling(Scaling.stretch);
```

![demonstration](https://user-images.githubusercontent.com/12948924/183677142-33746e58-70bc-41e2-a02e-c568a632a06d.jpg)

If you use an advanced drawable like NinePatchDrawable, you may actually want this functionality.

![demonstration](https://user-images.githubusercontent.com/12948924/183682300-88d7e913-c7a0-45a9-936c-cbc9d2d96903.png)

If you only want it to scale in one direction, use stretchX or stretchY

```java
image.setScaling(Scaling.stretchX);
```

![demonstration](https://user-images.githubusercontent.com/12948924/183683540-34cd67cd-8824-4b23-ba64-216dae4360a8.png)

```java
image.setScaling(Scaling.stretchY);
```

![demonstration](https://user-images.githubusercontent.com/12948924/183684210-d7051f20-10ea-4692-9f30-b38cdd647e3a.png)

### none
This ensures that no matter what your image is not going to be scaled. This affects the minWidth and minHeight of the image. This is great for smaller images or parts of your interface that don't change.

```java
image.setScaling(Scaling.none);
```

![demonstration](https://user-images.githubusercontent.com/12948924/183685315-551f845a-43d0-426b-bdbf-ed34050e0cf9.png)

This is not great when the layout is shrunken down below these preferred dimensions.

![demonstration](https://user-images.githubusercontent.com/12948924/183690327-bb2a092d-1977-4d71-be0f-7043a9a92574.png)

### fit
Fit keeps the image scaled so that it will fit in the dimensions of the widget while maintaining its original aspect ratio. That means it's going to be smaller in one direction if the size of the widget is changed.

```java
image.setScaling(Scaling.fit);
```

![demonstration](https://user-images.githubusercontent.com/12948924/183686023-611b8c8e-90fa-4e2e-ae82-2c363c17f189.png)

![demonstration](https://user-images.githubusercontent.com/12948924/183689241-0ade3c7c-f2e9-4925-8cdd-1116f0cd8d74.png)

### contain
Contain is like fit, but it will not scale the image if its smaller than the target.

```java
image.setScaling(Scaling.contain);
```

![demonstration](https://user-images.githubusercontent.com/12948924/183686360-ee78ef1c-494c-42e6-a314-2c0b2ff369af.png)

![demonstration](https://user-images.githubusercontent.com/12948924/183686904-c0270b0c-690a-4ceb-bb98-2adb687ce71e.png)

### fill
Fill keeps the image scaled so that it will fill the entire space of the widget while maintaining its original aspect ratio. That means that some of the image can be cropped off depending on the size of the widget.

```java
image.setScaling(Scaling.fill);
```

![demonstration](https://user-images.githubusercontent.com/12948924/183687576-cf5a93b2-0e3c-417d-ba7f-1c2444d1426a.png)

### fillX, fillY

FillX is like fill, but will only make sure that horizontal space is filled. The rest of the image is cropped. FillY is the same for the vertical space.

```java
image.setScaling(Scaling.fillX);
```

![demonstration](https://user-images.githubusercontent.com/12948924/183688245-46ee27a8-2a4f-4ea5-98a2-528a45a98499.png)

![demonstration](https://user-images.githubusercontent.com/12948924/183688110-472a2525-c0a9-49fb-90d2-c24567953294.png)

```java
image.setScaling(Scaling.fillY);
```

![demonstration](https://user-images.githubusercontent.com/12948924/183687868-35a15a0f-ae40-44e8-b10d-a06a4e942a44.png)

![demonstration](https://user-images.githubusercontent.com/12948924/183688617-e957d48d-e1c5-4b43-b3bb-3536008b80f0.png)

## Alignment

You can further refine the appearance of your image by pairing an alignment to your scaling. Given enough space in your layout, you can control the placement of the drawable within the bounds.

```java
image.setAlign(Align.topLeft);
```

![demonstration](https://user-images.githubusercontent.com/12948924/183690731-48d58823-f4c5-43c0-ae92-20c5042a2c74.png)

Of course if you use a Scaling like fill, you will not see any difference with the alignment you choose.

# Further Steps
Continue with [11 - Touchpads](https://github.com/raeleus/skin-composer/wiki/Touchpads) or return to [the table of contents](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up:-Scene2D.UI-Tutorials).