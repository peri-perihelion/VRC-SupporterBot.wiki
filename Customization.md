## Within `settings.toml`
The settings file provides a ton of adjustment to how the text is ultimately brought together. Below is a description of each setting, with sample values to show how to customize them.
- `preface = "text"`
  - This is the text at the beginning of the file, displayed once. A header essentially.
- `delimiter = ", "`
  - The seperator between each username.
- `joiner = "\n"`
  - The seperator between 
- `head = "<color = "2596be">"`
  - Text displayed at the *start* of each block of supporter names. Useful for opening tags.
- `tail = "</color>\n`
  - Text displayed at the *end* of each block of supporter names. Useful for closing tags.
- `close_delay = 5`
  - Time (in seconds) until the program closes after completion

Rich Text tags, like `<color=#2596be>red text</color>` and `<b>bold text</b>`, can allow you to color or bold certain regions of text. Check out the [TextMeshPro Docs](https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/manual/RichText.html) to see a full list of supported tags. I encourage you to get creative! You can open and close tags whenever you want, its all just text!

[Escape sequences](https://doc.rust-lang.org/reference/tokens.html#ascii-escapes), such as `\n` (creates a new line), are also supported. Most of these wont be any good for our use case, as they're more useful for the programming than display, but feel free to experiment!

## Within Unity
All of the standard TextMeshPro customization should work just fine, as our code only modifies the actual text within it. <br>
![An image of the TextMeshPro Inspect Window in Unity](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/customization/unity-textbox.png)

If your comfortable programming, you could even do something cool with the script itself! <br>
![An image of the TextMeshPro Inspect Window in Unity](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/customization/unity-code.png)
<br>I've intentionally left the Udon script as simple as possible, and labeled each section according to how it works. Now is as good a time as any to learn to code! :3