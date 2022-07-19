![](https://github.com/tommyettinger/textratypist/raw/main/images/logo_animated.gif)

[TextraTypist](https://github.com/tommyettinger/textratypist#textratypist) is an advanced text rendering library created by Tommy Ettinger to be used with Scene2D. This enables the ability to mark text with font effects like bold, italics, and underlining. See TextraLabel as a replacement for Label. The library also includes a modified version of Rafa's [TypingLabel](https://github.com/rafaskb/typing-label#typinglabel) for many typing effects.

TextraTypist Playground is a module of Skin Composer used to help construct the markup necessary for rendering a TextraLabel or TypingLabel. By following this guide, you will be able to use the utility to type your text, apply formatting, and then copy the resulting code to your own project.

# Preparation

Using the latest version of Skin Composer, create a new project or open an existing one. If you wish to use your own fonts with TextraTypist, go to Project >> Fonts and create the fonts that you want to use. Note that TextraTypist only allows for up to 15 fonts in a single family, so Playground will only recognize the first 15 that you have created. These can be Bitmap or FreeType fonts.

To implement TextraTypist in your own libGDX project, follow the [setup guide on GitHub](https://github.com/tommyettinger/textratypist#how-do-i-get-it). Create a TypingLabel and implement it in your UI layout. You will copy the text you create in Playground and paste it into this label.

# Creating Text

To begin, go to Project >> TextraTypist Playground. You will be prompted to choose a Standard Font Family or a Skin Font Family.

![image](https://user-images.githubusercontent.com/12948924/168633540-534bf734-2c8a-40a0-9a9c-0c060110f9c6.png)

The font family controls what fonts you will have available to you when you use Playground and indicate which fonts are going to be used in the Label.

* Standard Font Family allows you to use the fonts bundled with TextraTypist. These are always available and easiest to implement. There are more font families available including distance field fonts, however these have been omitted from Playground for ease of use. It is an exercise for the user to implement these.

* Skin Font Family is a family created from the fonts in your Skin Composer skin. The names that you have defined your fonts with will be used in the program. You must construct the font family in your project code in order for these names to work correctly in your game.

You will come to the "Home" screen of the TextraTypist Playground.

![image](https://user-images.githubusercontent.com/12948924/179783631-89744b12-57cb-412e-8640-8334eb3a5df9.png)

The menu buttons allow you to navigate through the different screens.

![image](https://user-images.githubusercontent.com/12948924/168633744-bacf4d23-03aa-4f92-aee1-0673585756b2.png)

The Formatting Bar contains all the functions available for applying effects and formatting to your text.

![image](https://user-images.githubusercontent.com/12948924/168634166-e4df252e-4282-48cf-a579-32c2fed04080.png)

The Code text area allows you to type your text and modify the formatting tokens on the fly.

![image](https://user-images.githubusercontent.com/12948924/168633925-c4899cbb-68cd-49d2-a494-7db036f50543.png)

The Preview label shows you a live preview of the TypingLabel. It is updated automatically and repeats the animation with every new key stroke in the Code text area.

![image](https://user-images.githubusercontent.com/12948924/179783500-32b65335-3a1d-47a6-ad04-5b5af732f42d.png)

## Basic Formatting

Type text in the Code text area, then highlight the text that you want to modify.

![image](https://user-images.githubusercontent.com/12948924/168634418-259b16ca-1201-4cfe-b287-be75b901dbb3.png)

Click the ![image](https://user-images.githubusercontent.com/12948924/168634529-913a0b38-d95a-4e5c-8342-9337619e5e05.png) button to apply bold.

Notice that tokens have been added to the beginning and end of the selection. That means the formatting will only apply to that selection.

![image](https://user-images.githubusercontent.com/12948924/168634612-cb24bdd8-a1bb-486b-88ec-70b587d12d4d.png)

![image](https://user-images.githubusercontent.com/12948924/168634733-3dd7bca9-d455-4a67-be89-7fe63ef0d334.png)

Another technique is to single click where you want formatting to begin.

![image](https://user-images.githubusercontent.com/12948924/168825640-174b3532-a1af-48b4-a2da-4af0a37583cc.png)

Then click the "B" button. This time, a single token has been added. All text from this point on will be bold.

![image](https://user-images.githubusercontent.com/12948924/168825701-8a8f7093-1b0b-4e65-902a-87205a8647ee.png)

![image](https://user-images.githubusercontent.com/12948924/168825770-4e7a25fe-1c91-45e8-9518-c537fb5748a8.png)

You can combine various tokens to achieve multiple appearances very much like a typical rich text editor.

![image](https://user-images.githubusercontent.com/12948924/168825915-3d355191-d8da-4a76-994e-077dd569325b.png)

![image](https://user-images.githubusercontent.com/12948924/168825967-f7a32c44-7364-4d3b-9771-ae1fa4aaa499.png)

***

![image](https://user-images.githubusercontent.com/12948924/168826209-2188bf48-4749-40e7-a5fb-06b5f25bf363.png) Applies bold formatting, making the text look thicker and creates emphasis.

![image](https://user-images.githubusercontent.com/12948924/168826321-9b9db026-c8a8-4d4a-b185-9575f55ab355.png) Applies italics formatting, slanting the text and creating a different kind of emphasis.

![image](https://user-images.githubusercontent.com/12948924/168826428-215cf33a-4f1a-4df6-a037-aab4c4a7aa57.png) Superscript decreases the font size and elevates the text above the line. This is often used for exponents in math.

![image](https://user-images.githubusercontent.com/12948924/168826473-558e9972-d3d3-4d4f-b066-5e01c9b3e1db.png) Subscript decreases the font size and lowers the text below the line. This is often used in chemical formulas.

![image](https://user-images.githubusercontent.com/12948924/168826505-1a01b1cc-1463-4978-b025-d7f6cba7e00d.png) Midscript decreases the font size and places text at the center of the line. This is an in-between of superscript and subscript.

![image](https://user-images.githubusercontent.com/12948924/168826539-f5d6fb73-dc12-451c-8724-4f0446f1c5a6.png) Applies underlining to the text. This can draw attention to a particular phrase. The line is created from the underscore character specified in the font.

![image](https://user-images.githubusercontent.com/12948924/168826581-4a3b7002-dc54-4625-b836-2c3e21863a07.png) Applies a strikethrough to the text. This can invalidate a phrase without deleting it entirely. The line is created from the dash character specified in the font.

![image](https://user-images.githubusercontent.com/12948924/168826617-c35eb9f8-ae2c-43bc-8348-b0cc1751579b.png) Uppercase Mode makes all text appear as capital despite whatever case they are written in.

![image](https://user-images.githubusercontent.com/12948924/168826649-a31f9497-43fd-42fc-b50e-02be2e6ba823.png) Lowercase Mode makes all text appear as lowercase despite whatever case they are written in.

![image](https://user-images.githubusercontent.com/12948924/168826686-7c4e21d0-bfda-4195-b63b-64314f6387b8.png) Capitalize Each Word Mode capitalizes the first letter of each word despite whatever case they are written in.

![image](https://user-images.githubusercontent.com/12948924/168826722-dfe2d742-e689-41ea-9f92-b0c820448142.png) Resets all formatting and effects to the defaults of the label.

Alternatively, you can just type your own tokens if you happen to know the names. See the [token documentation](https://github.com/tommyettinger/textratypist#and-now-its-got-style).

## Effects

Click the ![image](https://user-images.githubusercontent.com/12948924/168826803-0a2255f4-0f61-4264-87cb-f9c4eee5bd40.png) button to open the effects preview.

![image](https://user-images.githubusercontent.com/12948924/168827348-89f0eef3-0a79-4277-a090-3056448c97cd.png)

You can choose an effect from the select box.

![image](https://user-images.githubusercontent.com/12948924/168827463-976ccc52-e1f8-45f6-9562-7978aa099810.png)

You can change the values by typing a new one in the field or using the buttons to the right. The preview will update as you make changes.

![image](https://user-images.githubusercontent.com/12948924/168827644-a1ba8ee7-22c9-479b-bae9-c5078478e2d8.png)

![java_Q5jcTv21Bx](https://user-images.githubusercontent.com/12948924/168830725-1282e01e-d46e-4f70-8f49-4180ddc8158c.gif)

Boolean values can be activated or deactivated by clicking on them.

![image](https://user-images.githubusercontent.com/12948924/168827734-6bf2f798-7c34-473c-8ecc-747c04667c6a.png)

For effects that require colors, click the swatch to open the color picker.

![image](https://user-images.githubusercontent.com/12948924/168827843-fa9b0934-8e66-4443-aaa1-662c62ffc8fd.png)

![image](https://user-images.githubusercontent.com/12948924/168827943-0ca3c7eb-4a66-4583-8548-01da93beddc2.png)

"Var" and "Event" take text input to link your typing animation with your game code.

![image](https://user-images.githubusercontent.com/12948924/168828105-c99076d3-910c-489e-9962-90c991009ef7.png)

Click "OK" to insert the token into the text. If you've made changes to the default values, the token will include your parameters.

![image](https://user-images.githubusercontent.com/12948924/168831209-5fa1952b-ccc5-4e50-9122-e70c88113c6a.png)

Otherwise, the default token name will be used.

![image](https://user-images.githubusercontent.com/12948924/168831302-77bad0fa-cbba-4fdc-aba9-db82c42255a7.png)

If you have a range of text selected, opening and closing tokens will be created.

![image](https://user-images.githubusercontent.com/12948924/168829734-3e5bc09b-9c33-42f4-b7a3-756de6ce9273.png)

![image](https://user-images.githubusercontent.com/12948924/168829781-cfc459df-d17e-4daf-af54-2ae6794b9b19.png)

Select the "Reset" effect to reset all effects to the default typing effect.

![image](https://user-images.githubusercontent.com/12948924/168829939-064b2a9f-1048-4847-89fc-fddc038cd251.png)

Refer to the [TextraTypist documentation](https://github.com/tommyettinger/textratypist/wiki/Tokens) to learn more about effects and their parameters.

## Fonts

Click "Select a font..." to open the font menu. The available fonts depend on the chosen font family when Playground was launched.

![image](https://user-images.githubusercontent.com/12948924/168831492-721f113b-ee80-4d84-bfcf-69495ab1cfee.png)

Choosing a font inserts the token into the text.

![image](https://user-images.githubusercontent.com/12948924/168831638-90e92f81-f897-4705-9f70-ae848536bc3c.png)

![image](https://user-images.githubusercontent.com/12948924/168832235-ba3580b1-5dfb-4ca7-83cf-8c7b0227501e.png)

If you have a range of text selected, opening and closing tokens will be created.

![image](https://user-images.githubusercontent.com/12948924/168831905-f409ce89-220b-4507-b9fc-f50f1c28a478.png)

![image](https://user-images.githubusercontent.com/12948924/168832137-9f826bdf-45d0-4f91-9ec3-0cc5942b0b53.png)

Select "Default" to reset the font to the label's default font.

![image](https://user-images.githubusercontent.com/12948924/168832082-d6bb0de8-049e-4e69-a21c-22aef4403e3f.png)

The function of fonts in your game is dependent on the correct font family being loaded and/or created in code. See the [font section](https://github.com/tommyettinger/textratypist#but-wait-theres-fonts) of the TextraTypist documentation.

## Size

Click "Select a size..."

![image](https://user-images.githubusercontent.com/12948924/168835346-29bed269-abe8-4c11-8bce-f5ee8345a0a0.png)

Choosing a size inserts the token into the text.

![image](https://user-images.githubusercontent.com/12948924/168835695-fbe70bd5-60b6-44c7-a335-47986039488c.png)

![image](https://user-images.githubusercontent.com/12948924/168835746-95d21771-bf6a-4c12-a66d-65c1faecd650.png)

If you have a range of text selected, opening and closing tokens will be created.

![image](https://user-images.githubusercontent.com/12948924/168835553-7c0e26c4-5563-4f20-92a8-1311a0158cb7.png)

![image](https://user-images.githubusercontent.com/12948924/168835596-c764dd84-15cf-43af-9d05-09bfd6d77a7e.png)

You can change the size of the text to a more precise number by changing the value in the token. The size is capped at a maximum of 375%.

![image](https://user-images.githubusercontent.com/12948924/168835910-67b44abf-0016-4b7d-866f-7acb2f1fa960.png)

Select "Default" to reset the size to the label's default size.

![image](https://user-images.githubusercontent.com/12948924/168835959-d0b911b7-59a2-4784-aaba-a700279f49ca.png)

The appearance of scaled fonts is dependent on the font chosen. If a font has been configured for distance field, it will scale up without any artifacts.

![image](https://user-images.githubusercontent.com/12948924/168836056-a152a931-c6c9-4a3b-9637-8d896f4f24b2.png)

Traditional fonts will look blurry at larger scales.

![image](https://user-images.githubusercontent.com/12948924/168836367-4f2705db-ffaa-4ace-9502-2d2826fa440a.png)

## Color

Click "Select a color..."

![image](https://user-images.githubusercontent.com/12948924/168836920-159739d3-1b77-48f3-bf1c-9dc32a87a558.png)

Choosing a named color will insert the corresponding color token into the text.

![image](https://user-images.githubusercontent.com/12948924/168836998-7a08e42a-f069-4564-91b6-c2a483cabac7.png)

![image](https://user-images.githubusercontent.com/12948924/168837037-3c080810-3fb2-4156-926e-903840a9fda3.png)

If you have a range of text selected, opening and closing tokens will be created.

![image](https://user-images.githubusercontent.com/12948924/168837234-5786621f-02a2-4e10-8efc-2e18c80cfb69.png)

![image](https://user-images.githubusercontent.com/12948924/168837277-d7521a8c-33fe-4e91-8e0d-55b83c439bba.png)

Select "Default" to reset the color to the label's default color.

![image](https://user-images.githubusercontent.com/12948924/168837340-4fee045a-dfdf-4853-887b-b25917ff953f.png)

Choose "More colors..." to open the color picker.

![image](https://user-images.githubusercontent.com/12948924/168837417-e6661bb2-b2ff-4fe7-be06-563aa3d59a33.png)

![image](https://user-images.githubusercontent.com/12948924/168837484-52301553-b1b9-4e47-becd-ea8c2e618113.png)

You can mix a color using any of the available color models.

![image](https://user-images.githubusercontent.com/12948924/168837626-c8439eb6-d3b0-4677-96cb-857685545d7d.png)

You can also enter a six or eight digit hexadecimal value in the field.

![image](https://user-images.githubusercontent.com/12948924/168837737-9acfe350-58b6-426a-ab4a-7b6174863e28.png)

Or you can select a color from the swatches menu.

![image](https://user-images.githubusercontent.com/12948924/168837864-3f97b799-5564-48fb-841a-6150e79660eb.png)

To store your currently mixed color for selection later, click the "+" button under "Custom".

![image](https://user-images.githubusercontent.com/12948924/168837949-b7476d1d-8870-41a1-8e4c-77175cc07142.png)

![image](https://user-images.githubusercontent.com/12948924/168838023-fbe8cc68-80e3-415e-a3c1-2207dffe7290.png)

You can drag your custom colors into your preferred order. Drag a custom color away to remove it.

![image](https://user-images.githubusercontent.com/12948924/168838298-c62736c0-83dd-4bb1-a129-88dc55a6f39e.png)

Click "OK" to finalize your color selection. "Cancel" to exit the dialog.

# Implementing Text

View the preview of your TypingLabel in the bottom portion of the window.

![image](https://user-images.githubusercontent.com/12948924/179784068-32d8f0ad-6645-4128-aefc-ad9a4be53ffb.png)

Click the 
![image](https://user-images.githubusercontent.com/12948924/179784773-b3f4232c-9ad3-480c-b11f-0e772143e974.png)
 button to stop the label from automatically animating when the code is changed. This is good for long texts or when you intend to only use a TextraLabel. Clicking it again will re-enable the animation and play it over again.

Click the ![image](https://user-images.githubusercontent.com/12948924/168838884-43ae7851-3b87-42e1-9364-1410f5ddc853.png) button to choose a different background. It is best to test your text against a background that closely matches what will be seen in game.

![image](https://user-images.githubusercontent.com/12948924/179785128-2b545495-bbeb-4f48-bca6-140c019b846e.png)

Once you are satisfied with the result, click the ![image](https://user-images.githubusercontent.com/12948924/168839209-a136c0dc-6aef-46b0-b881-f6a9b147feff.png) button under "Code". This copies the tokenized text to the clipboard.

In your code, prepare a TypingLabel or TextraLabel as specified in the [TextraTypist documentation](https://github.com/tommyettinger/textratypist#how-do-i-get-it). Note that TextraLabel does not display animated typing effects.

![image](https://user-images.githubusercontent.com/12948924/168839700-92c167cf-dcd0-45c3-8f14-5e2c2853fad0.png)

Paste the text as a parameter to the constructor of your label. Ensure that the text is quoted and escaped correctly.

![image](https://user-images.githubusercontent.com/12948924/168839842-1a0e6ad6-6b92-462a-9a11-7c642f9baa93.png)

To copy the plain text version without tokens, return to TextraTypist Playground and click the ![image](https://user-images.githubusercontent.com/12948924/168839209-a136c0dc-6aef-46b0-b881-f6a9b147feff.png) button under "Preview".

# Finishing Up

To return to Skin Composer, click "File" and select "Quit to Skin Composer".

![image](https://user-images.githubusercontent.com/12948924/168840036-044dbcac-3b0d-4a43-8218-b09d28097407.png)

Note that your text is not persisted when you return to the Playground and it is not saved with your Skin Composer project. Custom colors, however, are persisted between all sessions.