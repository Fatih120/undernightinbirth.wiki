![Screenshot_20220418_222805](https://user-images.githubusercontent.com/18276369/163865043-1bcfe3e4-d31f-4de2-a9db-e3bf79efac7f.png)

Hantei-chan makes it somewhat easy to modify HA6 (Hantei 6) files to start working on modifications to UNIB and other French Bread games [note that classic Melty Blood graphics and movesets are roughly 1/3rd the size of modern games]. This document won't go over the technical details of the file format itself - only in the view of Hantei-chan itself.

## File

**New File**  
**Close File**  
**Load from .txt...**  
**Load HA6...** - Loads a HA6 moveset.  
**Load HA6 and Patch...**  
**Save**  
**Save as...**  
**Load CG...** - Loads the Character Graphic file that lets you have a visual of the edited moveset.  
**Load parts...** - Loads the .pat file for effects.  
**Load Palette...** - Loads the .pal file so you can preview colours.  
**Exit**  

# Pattern

Patterns are individual animation sets that are used for every single action a character may make, such as standing still, walking, jumping, blocking, including the meat of it all, their entire attack library. The names are in Japanese `(is renaming an issue for other files?)`, though it's not too difficult to know what the pattern is for while loading in the CG file. On top of this, the characters all use the name pattern number for the same motion. For example, all characters will use pattern 0 for their idle standing animation.

**For a list of all the patterns' uses in UNIB, please refer to [this file on the repo](https://github.com/Fatih120/unib-data/blob/master/patterns.txt).**

Under the pattern selection dropdown, a horizontal slider (or the arrows next to it) lets you choose the frame to edit, in which all patterns start at frame 0. You can also **Animate** the pattern in real time to see how it'd look in-game.

**Pattern name** - Name of the pattern. `I've used renamed copies by accident, but it doesn't seem to be an issue at all - so far.`
**Code name** - Seems to be used for certain patterns, likely for modifying in the mv.txt and other areas. Some examples show commands, such as 137's `214EX_JHit`, or some Ukemi (recovery) related patterns.
**PSTS**  
**Level**  
**PFLG**  

Hantei-chan lets you copy and paste entire patterns, which is good for editing similar patterns. I do not know what **Push pattern copy** and **Pop all and paste** are for.

# State

# Animation

## Tools

# Attack

# Effects

# Conditions