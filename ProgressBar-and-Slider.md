In many games you will need to demonstrate loading progress, experience points, or even player health. These all can be displayed with the use of a ProgressBar. A Slider is an interactive version of ProgressBar. This is useful for quickly getting numeric input from a user without forcing them to type a precise number.

# ProgressBarStyle
"background" is the empty bar portion of the widget. This is what the widget would look like at a value of 0. It is advised to use a 9patch or TenPatch here to ensure the widget can be stretched. This also allows you to specify the content area where the bar will be filled.  
![progress-bar-back](https://user-images.githubusercontent.com/12948924/104992861-bdf8ba80-59d6-11eb-9036-4b86d5505875.png)

"knobBefore" is the part of the bar that stretches to the width of the widget's content area as the bar is filled. You must make sure that the drawable allows you to specify a MinWidth of 0 or you will have visual errors when the ProgressBar is set to its minimum.  
![progress-bar](https://user-images.githubusercontent.com/12948924/104992892-cb15a980-59d6-11eb-9cbb-018e0e75634a.png)

Think of Street Fighter. Player 2's health bar is reversed from Player 1's. You can achieve this same affect by using "knobAfter" instead of "knobBefore".

"knob" is the icon at the tip of the ProgressBar. This isn't usually used.  
![slider-h-knob](https://user-images.githubusercontent.com/12948924/104992650-56db0600-59d6-11eb-9247-ae5fa3cb05b6.png)

You can specify disabled states for the widget: "disabledKnob", "disabledKnobBefore", and "disabledKnobAfter".  
![slider-h-knob](https://user-images.githubusercontent.com/12948924/104993538-d917fa00-59d7-11eb-9334-35869b5e4d35.png)  
![progress-bar](https://user-images.githubusercontent.com/12948924/104993689-11b7d380-59d8-11eb-934d-89f4ab9028f8.png)

ProgressBar takes two default styles: "defaultHorizontal" and "defaultVertical". Make sure to supply both if you plan on using them.  
![progress-bar-back](https://user-images.githubusercontent.com/12948924/104992861-bdf8ba80-59d6-11eb-9036-4b86d5505875.png)
![image](https://user-images.githubusercontent.com/12948924/104993326-88a09c80-59d7-11eb-847f-6b779cc1276a.png)

## Advanced Styles
There are advanced techniques to achieving a ProgressBar with a repeating pattern or rounded corners. See the discourse and tutorial [here](https://github.com/raeleus/skin-composer/wiki/The-Man-Who-Killed-Hitler-and-then-The-Progress-Bar).

You can use a progress bar to make something like a mana orb from Diablo given these methods, for example. The possibilities are endless.  
![image](https://user-images.githubusercontent.com/12948924/105191247-b4ad4200-5aeb-11eb-952e-123974747a97.png)

# ProgressBar Layout
A simple ProgressBar can be added with a few parameters. The min, max, and stepSize depend on what you plan on doing with the bar. If you are making a loading bar for the asset manager for example, you'll want to set the min to 0, the max to 1, and the step to something like .01f. A health bar would go from 0 to maximum player health.
```java
ProgressBar progressBar = new ProgressBar(0, 100, 1, false, skin);
root.add(progressBar);
```
![image](https://user-images.githubusercontent.com/12948924/104983601-ede99300-59c1-11eb-8180-c14eb87072fb.png)

The step size determines how staggered the *notches* are between each visual position.
```java
ProgressBar progressBar = new ProgressBar(0, 100, 25, false, skin);
root.add(progressBar);
```
![361WNhaY7K](https://user-images.githubusercontent.com/12948924/104990940-82f48800-59d2-11eb-9a8a-9525842760e4.gif)
```java
ProgressBar progressBar = new ProgressBar(0, 100, .1f, false, skin);
root.add(progressBar);
```
![dt5sSa0bpE](https://user-images.githubusercontent.com/12948924/104991048-b7684400-59d2-11eb-8944-8e95c9e6d7a3.gif)

You can set the animation duration to smooth out the movements of the bar. This is helpful if your loading progress is broken up in large chunks.
```java
progressBar.setAnimateDuration(.25f);
```
![yaCueCGnJW](https://user-images.githubusercontent.com/12948924/104991769-61949b80-59d4-11eb-96a2-43196edea841.gif)

Setting the ProgressBar to vertical results in an error if the "defaultVertical" style does not exist.
```java
ProgressBar progressBar = new ProgressBar(0, 100, 1, false, skin);
```
```
Exception in thread "main" com.badlogic.gdx.utils.GdxRuntimeException: No com.badlogic.gdx.scenes.scene2d.ui.ProgressBar$ProgressBarStyle registered with name: default-vertical
```

# SliderStyle
Slider is a kind of improved version of ProgressBar with the addition of a sliding knob that reacts to a user click. This means that you should specify a "knob" drawable so the user knows that they can click on it. Slider consists of the same drawables as its parent with the addition of "knobOver" and "knobDown". These two states don't usually need to be different.  
![slider-knob](https://user-images.githubusercontent.com/12948924/104993838-4f1c6100-59d8-11eb-98f0-6fda0bad9971.png)
![slider-knob-over](https://user-images.githubusercontent.com/12948924/104993870-5e9baa00-59d8-11eb-94c7-2634bc27dba8.png)

# Slider Layout
Slider is laid out in pretty much the same way as ProgressBar above.
```java
Slider slider = new Slider(0, 100, 1, false, skin);
slider.setValue(50);
root.add(slider);
```
![image](https://user-images.githubusercontent.com/12948924/105192323-d3f89f00-5aec-11eb-868b-e44049c6303b.png)

Getting the value while it is being dragged is a simple process.
```java
slider.addListener(new ChangeListener() {
    @Override
    public void changed(ChangeEvent event, Actor actor) {
        Slider slider = (Slider) actor;
        System.out.println(slider.getValue());
    }
});
```

# Further Steps
To see my humorous take on explaining the ProgressBar, read [The Man Who Killed Hitler and then the Progress Bar](https://github.com/raeleus/skin-composer/wiki/The-Man-Who-Killed-Hitler-and-then-The-Progress-Bar). This article goes over some more advanced techniques worth learning.

I have created a widget called [RangeSlider](https://github.com/raeleus/stripe/wiki/RangeSlider) that allows the user to specify a range instead of a single data point.

The next chapter is [09 - SplitPane, HorizontalGroup, and VerticalGroup](https://github.com/raeleus/skin-composer/wiki/SplitPane-HorizontalGroup-and-VerticalGroup). You can also return to [the table of contents](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up:-Scene2D.UI-Tutorials).