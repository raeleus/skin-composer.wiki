CheckBox actually inherits from [TextButton](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up-01:-Buttons), so you can apply the techniques from the [previous tutorial](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up-01:-Buttons) to these widgets. In fact, CheckBox behaves almost exactly like ImageTextButton, making the class redundant. Nevertheless, some checkbox techniques can be learned in this space.

# CheckboxStyle
Unselected checkboxes usually have an empty square followed by text. "checkboxOff" is the drawable for the empty box. Notice that you have to add some white space to the right of the image to ensure that the text is not pressed up against the graphic.  
![checkbox](https://user-images.githubusercontent.com/12948924/103441473-0eb09b00-4c03-11eb-81f3-44dd91c692bb.png)

"font" is the font you wish to use for the text. As with TextButton, you can color the font based on the state with "fontColor", "downFontColor", and the like.

When the checkbox is selected, it usually has a tick mark in it. This can be a check mark, an "x", a square, or whatever fits your fancy. Set this Drawable as your "checkboxOn" value.  
![checkbox-checked](https://user-images.githubusercontent.com/12948924/103441474-1a9c5d00-4c03-11eb-9e6b-e1ba4ea4aa9b.png)

Similarly, set the "checkboxOver", "checkboxOnOver", "checkboxOffDisabled", and "checkboxOnDisabled" fields to their corresponding values.  
![checkbox-pressed](https://user-images.githubusercontent.com/12948924/103441477-2556f200-4c03-11eb-9895-4eebd1c89c05.png)
![checkbox-checked-pressed](https://user-images.githubusercontent.com/12948924/103441481-2b4cd300-4c03-11eb-9a10-218520d87bef.png)
![checkbox-pressed](https://user-images.githubusercontent.com/12948924/103441509-5cc59e80-4c03-11eb-956c-f946b87ca4cf.png)
![checkbox-checked-pressed](https://user-images.githubusercontent.com/12948924/103441526-7ebf2100-4c03-11eb-934f-3fa4e6830b75.png)

## Radio Buttons

Radio buttons are merely checkboxes with circular images instead of square ones. Some UI toolkits want to make a distinction between the two, but there doesn't have to be. I believe the call for a RadioButton class is a pointless one.  
![radio](https://user-images.githubusercontent.com/12948924/103441566-c5ad1680-4c03-11eb-9d90-ebfdbbe95d7d.png)
![radio-checked](https://user-images.githubusercontent.com/12948924/103441568-c8a80700-4c03-11eb-84f5-e88cf15012d3.png)
![radio-pressed](https://user-images.githubusercontent.com/12948924/103441573-cb0a6100-4c03-11eb-94ba-d0e2f827057d.png)
![radio-checked-pressed](https://user-images.githubusercontent.com/12948924/103441574-ccd42480-4c03-11eb-8812-bc24dfc49043.png)

# Button Groups
But how do you get the _behavior_ of a radio button if you don't have a RadioButton class? Usually you can only select one radio in a group of radio buttons. The simple answer is the ButtonGroup. ButtonGroup can collect any assortment of buttons and apply rules to them. All CheckBoxes are TextButtons, so they qualify.
```java
ButtonGroup<CheckBox> buttonGroup = new ButtonGroup<>();

CheckBox checkBox = new CheckBox("Choice 1", skin, "radio");
root.add(checkBox);
buttonGroup.add(checkBox);

root.row();
checkBox = new CheckBox("Choice 2", skin, "radio");
root.add(checkBox);
buttonGroup.add(checkBox);

root.row();
checkBox = new CheckBox("Choice 3", skin, "radio");
root.add(checkBox);
buttonGroup.add(checkBox);
```

If you want to be able to select more than one item at a time, see ButtonGroup#setMinCheckCount() and ButtonGroup#setMaxCheckCount().

```java
buttonGroup.setMinCheckCount(1);
buttonGroup.setMaxCheckCount(2);
```

If you exceed the max check count, the last checkbox to be selected will be unselected. You can change this behavior with ButtonGroup#setUncheckLast()

```java
buttonGroup.setUncheckLast(true);
```

You can add ChangeListeners to each of your checkboxes like a Button. An alternative is overriding the ButtonGroup#canCheck() method.

```java
ButtonGroup<CheckBox> buttonGroup = new ButtonGroup<CheckBox>() {
    @Override
    protected boolean canCheck(CheckBox checkBox, boolean newState) {
        boolean returnValue = super.canCheck(checkBox, newState);
        
        switch (getCheckedIndex()) {
            case 0:
                System.out.println("The first checkbox was selected.");
                break;
            case 1:
                System.out.println("The second checkbox was selected.");
                break;
        }
        
        return returnValue;
    }
};
```

The reason you'll want to override canCheck() is that you can return false if you don't want a checkbox to be checked based on your own criteria.

```java
CheckBox wearHatcheckBox = new CheckBox("Wear hat", skin);
root.add(wearHatcheckBox);
boolean hasHat = false;
ButtonGroup<CheckBox> buttonGroup = new ButtonGroup<CheckBox>() {
    @Override
    protected boolean canCheck(CheckBox checkBox, boolean newState) {
        boolean returnValue = super.canCheck(checkBox, newState);
        
        if (!hasHat && checkBox == wearHatcheckBox) return false;
        
        return returnValue;
    }
};
buttonGroup.add(wearHatcheckBox);
```

ButtonGroup can be applied to any kind of Button, not just CheckBox.

```java
ButtonGroup<TextButton> buttonGroup = new ButtonGroup<TextButton>();
```

# Further Steps
A major component to the interactive UI widgets you've learned is text, but what if you only wanted to display some basic information? Continue with [03  Labels and TextTooltips](https://github.com/raeleus/skin-composer/wiki/Labels-and-TextTooltips) or return to [the table of contents](https://github.com/raeleus/skin-composer/wiki/From-the-Ground-Up:-Scene2D.UI-Tutorials).