# Welcome to mi-ide reference manual

There are two sources of information in this Wiki to help you with mi-ide.

* Links to videos with tutorials
* Reference to more detailed and specific information.

## Table of contents

- [Introduction video](https://youtu.be/grHzfIvC6_I) (22 minutes, out dated)
- [Options](options)
- [Default keys](defaultkeys)

If you are looking for customizations and plugin development information, refer to [mi-ide Resources Wiki pages](https://github.com/hanspr/mi-sources/wiki)

<<<<<<< HEAD
## Introduction

### Status line 

The status line holds information on the current buffer you are editing.

* path
* `line/total lines,y` char position on the current line
* Pointer mode (mouse mode) allows you to change this settings
    * Access to modify current buffer settings
    * Indentation
    * end of line format (unix / windows)
    * Encoding
* Ins / Overwrite status
* Git status (if git is available and path has information)
* Version number

### Modes 

The editor has 3 modes.

#### Edit

This is the normal mode where you are editing your file.

If you enter in any of the next modes, you can go back by typing `Esc`

#### Navigation

`Ctrl N`

This mode allows you to navigate over the hole file in readonly mode.

You do not need to press the Alt key to move the cursor and you can performe all the current key board actions like: copy, paste, delete lines, select, save, etc.

#### Mouse mode (pointer mode)

`Ctrl P`

The mouse capture is activated on the terminal and allows you tu use the mouse to interact with different sections of the status bar y icon menu.

### Commands

When you press `Ctrl-e` you will sent to the bottom of the editor with a prompt.

By typing `Tab`. You will see a list of available commands. If a command contains `..` it means that is a group, you will have to type the group name, and then with tab you will be able to see the commands grouped under that name.

The commands are:

* __cd__ : change path `cd /newpath`
* __edit__: group
    * __settings__ : miide settings
    * __snippets__ : will allow you to edit the snippets for the language of your current opened and focused document.
* __git__: group
    * __diff__ : will execute git diff -w on the current path and show you the result on a new readonly tab.
    * __status__: will execute git status and show you the results on the bottom of your current opened document.
* __help__ : `help topic`
    * You can use Tab, to display the available topics
* __keys__ : group
    * bind : opens the binding key form
    * showkey: allows you to write a key combination and check the binding
* __log__: usefull for debuggin miide, and to check for error logged by the application
* __memusage__: memory usage of the application
* __menu__ : group. Access to the menu options.
    * __cloudsettings__ : configure your cloud clipboard
    * __keys__ : Open the keybindings form
    * __plugins__: Open the plugin manager
    * __settings__: Open the settings manager
* __open__: `open filename`
* __options__: group
    * __set__ : set global option `set option=value`
    * __setlocal__: set local option for current session
* __pwd__: current path location
* __raw__: look at the raw values of terminal events
* __reaload__: reload miide environment
* __saveas__: save your file with a different name `saveas name`
* __show__: group
    * __option__: an options value `option smartindent`
    * __snippets__: list all snippets currently loaded, loaded on a vertical read only view at the right. So you can scroll or search over it.
* __split__: group
    * __vertical__: split your window vertically
    * __horizontal__: split your window horizontally

You leave the prompt by typing : `Esc` , `Ctrl Q`

In the prompt you can navigate with the same Alt keys.

Up and Down keys allow you to navigate the current commands that you have executed in the session.
=======
- **Internal Copy Paste between your editors running in different servers**, no more : shift click dragging
    - Avoid the problem of copying extra characters, numbers from the ruler
    - Copying partial text on very long lines. Or having to split them with new lines to be able to copy the hole line in one select.
    - Multiple selects if the area to copy is across many rows
    - Rebuild and reformat everything on the destination
>>>>>>> 3b8fd5781827118db6e3631e0349571fb09afb4a
