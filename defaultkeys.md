# Default Keys

Below are simple tables of the default hotkeys and their functions.

Remember that most of the actions described below can be rebind it with the Key bindings Dialog.

![keybinding dialog](images/2019/09/keybinding-dialog.png)

To interact with the dialog:

1. Clic on the Test key: try your key combination to see if it is available, where is it used at this moment, or if the key is reserved by the editor or plugins
2. Be aware that Alt-A and Alt-a are considered different key combinations, but
Ctrl-A and Ctrl-a are the same key combination, the terminal looks at it as
Ctrl-A
3. When you find a free key, or you do not mind to unbined another action. Use the selected key typing it, in its corresponding field

## Simplified key map

In this image you may find the default key bindings for the editor.

![Key map](images/2019/09/layout.png)

__Ctl-K <key>__

![combo map](images/2019/09/combolayout.png)

The motivation for this key map layout is to be able no navigate the editor and options, without leaving the central row of your keyboard and search for the arrow keys, home keys, etc.

Of course there are a limited amount of keys available. So some sacrifices where made.

The main focus is to use the Alt key to navigate with your right hand.

The Alt key on the left hand, is manly focused on command, and text operations.

Navigation with Alt key:

* JKL: move the cursor, left, down, right.
* UIO: move the cursor, start of line, up, end of line
* The same keys with the Shift added will perform text selection in the same directions and amount of cursor movement.

## Navigation mode

When you type Ctrl-N you enter into a mode where pressing the Alt key is no longer necessary to move the cursor around the editor.

Using shift, and control keys, will work as documented on the key map. This mode is very useful when your are moving code around, and copy pasting.

## Pointer mode

When you type Ctrl-K p you activate the mouse capture of the terminal.

This will allow you to access the bottom statusline actions or the top left menu.

The menu offers sistema wide configurations, and the status line actions buffer configurations.

## Control Keys

They are used for actions like, save, open, search, find, goto line, move between views and tabs, etc.

## Amenities

|Key combination |Action                                                                                                                                                                                                                                                               |
|----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|`Alt-j`         |Left                                                                                                                                                                                                                                                                 |
|`Alt-k`         |Down                                                                                                                                                                                                                                                                 |
|`Alt-l`         |Right                                                                                                                                                                                                                                                                |
|`Alt-i`         |Up                                                                                                                                                                                                                                                                   |
|`Alt-u`         |Start of line                                                                                                                                                                                                                                                        |
|`Alt-o`         |End of line                                                                                                                                                                                                                                                          |
|`Alt-y`         |Page Up                                                                                                                                                                                                                                                              |
|`Alt-h`         |Page Down                                                                                                                                                                                                                                                            |
|`Ctrl-u`        |Delete char under cursor                                                                                                                                                                                                                                             |
|`Ctrl-/`        |multi comment the line or the full selection                                                                                                                                                                                                                         |
|`Ctrl-K g`      |Will search for a function declaration named under the cursor in your current file, and the files in the current path up to 1 level dow, for a function declaration based on the word under the cursor. If found will open the file on a new Split view on the right |
|`Ctrl-K h`      |Hint, will perform the same search for the function, but will only open a small helper window at the botton so you can see the declaration. Is used for reference                                                                                                    |
|`Ctrl-K p`      |Pointer (Mouse) mode                                                                                                                                                                                                                                                 |
|`Ctrl-n`        |Navigation mode                                                                                                                                                                                                                                                      |
|`Alt-n`         |Add a new cursor based on the current selection                                                                                                                                                                                                                      |
|`Alt-,`         |Remove the last cursor selected                                                                                                                                                                                                                                      |
|`Alt-.`         |Remove all cursors                                                                                                                                                                                                                                                   |
|`Alt-;`         |Skip next posible cursor selection                                                                                                                                                                                                                                   |
|`Ctrl-K <key>`  |Enables second key for final command (vscode like)                                                                                                                                                                                                                   |
|`Ctrl-k ⏽`      |Split vertical                                                                                                                                                                                                                                                       |
|`Ctrl-k _`      |Split horizontal                                                                                                                                                                                                                                                     |
|`Alt-Shift-S`   |trigger snippet based on the word on the left                                                                                                                                                                                                                        |
|`Alt-Shift-W`   |jump the the next snippet edit position                                                                                                                                                                                                                              |
|`Alt-Shift-A`   |accept snippet completion                                                                                                                                                                                                                                            |
|`Alt-Shift-D`   |cancel snippet completion and delete                                                                                                                                                                                                                                 |

## Results of my personal experience with this setup

I liked it so much, that I began rebindign all my environment.

* zsh
* vscode
* tiddlywiki
* thunderbird

And I have reduced the use of the mouse and moving my hand of the center row completly.

