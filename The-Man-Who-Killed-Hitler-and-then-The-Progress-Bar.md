# The Man Who Killed Hitler...

Progress Bars are easy to conceptualize, however they prove to be quite the task master when it comes to actually building them. Take it from the man who stalked the world's deadliest prey and lived to tell the tale... Follow this guide to learn several techniques to making successful progress bars for libGDX in Skin Composer.

## Rectangular Progress Bars
Rectangular progress bars are your most basic design and are my recommendation for most uses. These consist of a single background graphic and an image for the field "knobBefore". The background can be a nine patch, but the knobBefore should be a plain, old, run-of-the-mill, normal image. The nine patch contents should be sized precisely to accommodate the height of the knobBefore image. Ideally, the knobBefore should be one pixel wide.

In Skin Composer, you can specify the minWidth of drawables. Remember to specify that the minWidth of your knobBefore is 0 to ensure that the bar will not show anything when the value is 0.

Pros: Easy to make and scales to any size as you see fit.

Cons: Looks very plain, rigid.

Rating: OKAY, YEAH!

## Nine Patch Progress Bars

This technique is more of a cautionary tale. One might like the simplicity of the rectangular progress bar, but aspire to the greatness of the rounded progress bar. That's fine, but you'll notice using a normal graphic leads to distortion. The solution may seem simple: make a nine patch for knobBefore. In theory, the ends are supposed to stay static while the center gets stretched. You forget you're using libGDX. libGDX's implementation of nine patch is not perfect. For instance, when you set your progress bar it will look all sorts of hideous like this. Do not fall into the trap of trying to make your knobBefore a nine patch.

Pros: None. Perhaps it should get an "A" for effort.

Cons: Completely unusable in every measure.

Rating: A flying, flipping, FAILURE

## Tiled Progress Bars

Now this is the juice. TiledDrawable is coming back and in a very big way. If you want to make

# ...and then the Progress Bar

## Circular Progress Bars

## Ten Patch Progress Bars