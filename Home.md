### Restrictions

1. Textbox allows only 3 lines of text. It's a design restriction for Tame It!
2. 3 lines of text is approximately 80 characters. Longer words can cause troubles
3. Dialogue phrases can be divided into several phrases, but task/crafting results are not.
4. Cat and Octa don't know the human language. Hints for their phrases are simplified intentionally to emphasize that.

### How to install community translation into the game
1. Create directory `tl\<language>` in the game directory and place your files there. Where `<language>` is the language name
2. The game should start normally and your language will appear in the settings as text button
3. To replace text button with image, create images for it, using the template `tools\language_button.psd` and place them to the `game\gui\buttons\languages` directory

### How to create new translation
1. Clone repository (or download it as an archive)
2. Place `english` directory into `game\tl\` directory of the game, you need to create `tl`
3. Rename `english` into your language keyword (no caps, no spaces)
4. Replace all instances of keyword `english` in all files with your language keyword. You can do it with mass-replacement tool, for example in Notepad++ or any IDE

After that, you should see a new language button in the game settings menu. You can start translating and checking translated phrases in the game.

### Tools

Place `options2.rpy` into the `game` directory to enable developer mode in the game. You can find text length tester in the developer menu of the game.

### FAQ

```
    # game/dicts/task.rpy:2
    old "{e=smiley}{e=fence}{e=exclamation_white}{e=smiling_face}"
    new "Well, that's it! Looks pretty solid. A kind of protection at\u00A0last."
```
**Q**: What is `\u00A0`

**A**: It's a non-breaking space, to make it look like
```
Well, that's it! Looks pretty 
solid. A kind of protection 
at last.
```
in the game, instead of
```
Well, that's it! Looks pretty 
solid. A kind of protection at 
last.
```
**Q**: What is `\n` 

**A**: It's the line-breaking symbol, place it to manually move the rest of the line to the next line

**Q**: What is `%s`

**A**: It's a placeholder for insertion of dynamic data in the string. Like character name or item title.
Same with `%d`, `%f`, that's for numbers.

### Links

Ren'py translation documentation https://www.renpy.org/doc/html/translation.html