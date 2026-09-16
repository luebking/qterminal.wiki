# General use
DBus is the de-facto standard IPC in linux envinroments that allows applications to talk to each other. There are also CLI-tools that allow to remote-control supporting processes. The default one is dbus-send but Qt provides qdbus (or qdbus6) which provides a more convenient interface.

QTerminal exports the environment variables $QTERM_DBUS_SERVICE, $QTERM_DBUS_OBJECT and $QTERM_DBUS (the combination of the before) for scriptable access.

# Main
### **newWindow**
* **dbus_id** is the name of the new window that's used to access it via subsequent dbus calls, the
* **shell_command** is the process the window will run (defaults to $SHELL, eg. /bin/bash), the
* **workdir** is by default the $PWD of the running qterminal process (not from where you run qdbus!) and
* **columns** and _lines_ define the size in character metrics and default to the global default
* The **return value** is the pseudo-terminal inside, eg. /dev/pts/9

The special _shell_command_ **__qterm_canvas** will create a non-interactive terminal that can be used by writing into the pseudo-terminal device.

**Example:**<br>
`qdbus $QTERM_DBUS_SERVICE / newWindow test top "" 80 25`<br>

### newWindow termArgs
* **termArgs** is an internal data structure in form of QVariantMap, you cannot use this version from qdbus
### getWindows
* The **return value** is a QObjectPath list, with qdbus you will have to use _--literal__ to display it

`qdbus --literal $QTERM_DBUS_SERVICE / getWindows`
### getActiveWindow
* The **return value** is the QObjectPath of the active window (or "/" if no terminal is the active window)
### isDropMode
* The **return value** is _true_ or _false_ - depending on whether this process operates in the Quake-like drop-down mode
### toggleDropdown
* The **return value** is _true_ or _false_ - depending on whether this process operates in the Quake-like drop-down mode and the toggle succeeded

# Window
### activateWindow
### activateOrHide
This is meant for global shortcuts and constitutes a tri-state: inactive windows will be shown and activated, active windows will be hidden (not minimized)
### closeWindow

**Example:**<br>
`qdbus $QTERM_DBUS_SERVICE / newWindow test "" "" "" ""
qdbus $QTERM_DBUS_SERVICE /windows/test activateOrHide
qdbus $QTERM_DBUS_SERVICE /windows/test closeWindow
`

### newTab
* **dbus_id** is the name of the new tab that's used to access it via subsequent dbus calls, the
* **shell_command** is the process the window will run (defaults to $SHELL, eg. /bin/bash), the
* **workdir** is by default the $PWD of the running qterminal process (not from where you run qdbus!)
* The **return value** is the pseudo-terminal inside, eg. /dev/pts/9

### newTab
* **termArgs** is an internal data structure in form of QVariantMap, you cannot use this version from qdbus
* The **return value** is the QObjectPath of the new tab

### getTabs
* The **return value** is a QObjectPath list, with qdbus you will have to use _--literal__ to display it
### getActiveTab
* The **return value** is the QObjectPath of the active tab in this window

# Tab
### activateTab
### closeTab
### setLabel
* **label** is the new static label of the tab, and empty label will restore dynamic tab titles
### getTerminals
* The **return value** is a QObjectPath list of the terminal tiles in this tab, with qdbus you will have to use _--literal__ to display it
### getActiveTerminal
* The **return value** is the QObjectPath of the active tab (tile) in this tab
### getWindow
* The **return value** is the QObjectPath of the window holding this tab

# Terminal

### activateTerminal
### closeTerminal
### isActiveWindow
* The **return value** is _true_ or _false_ depending on whether the terminal is in the active window
### isExposed
* The **return value** is _true_ or _false_ depending on whether the terminal is considered "visible by the display server"<br>
(this means different things in different environments and not necessarily whether you can currently also see the window)
### hasFocus
* The **return value** is _true_ or _false_ depending on whether the terminal currently has the keyboard focus
### getTab
* The **return value** is the QObjectPath of the tab contaning this terminal
### newTab dbus_id shell_command workdir => newTerminalPty
This is the same function as in the window object, provided here for convenience
### setColorScheme
* **scheme_name** is the name of the color scheme to use (not path nor suffix)
**Example:**<br>
`qdbus $QTERM_DBUS_SERVICE $QTERM_DBUS_OBJECT setColorScheme Solarized`
### setBackgroundImage
* **file** is the path to the image file to use as background
* **mode** is a number that controls how the image is displayed
1. Stretch (entire area, ignores aspect ratio)
2. Zoom (as big as possible, honoring aspect ratio)
3. Fit (Center but scale down to fit into the terminal)
4. Center
5. Fill (fill the entire area, honoring aspect ratio and cut off the difference)
6. Tiled (repeated in both directions to fill the entire area)
7. TopLeft
8. TopRight
9. BottomLeft
10. BottomRight
**Example:**<br>
`qdbus $QTERM_DBUS_SERVICE $QTERM_DBUS_OBJECT setBackgroundImage ~/.local/share/backdrops/logo.png 8`

### setFont
* **font_name**
* **point_size**
**Example:**<br>
`qdbus $QTERM_DBUS_SERVICE $QTERM_DBUS_OBJECT setFont "MonoFur Nerd Font" 13`

### setSize
* **columns**
* **lines**

### splitVertical
### splitHorizontal
Create a new terminal tile, below or right of the current one
* **dbus_id** is the name of the new tab that's used to access it via subsequent dbus calls, the
* **shell_command** is the process the window will run (defaults to $SHELL, eg. /bin/bash), the
* **workdir** is by default the $PWD of the running qterminal process (not from where you run qdbus!)
* **newPercent** is how much of the size of the current terminal will be used for the new one
* The **return value** is the pseudo-terminal inside, eg. /dev/pts/9

### splitVertical
### splitHorizontal
**termArgs** is an internal data structure in form of QVariantMap, you cannot use this version from qdbus
* The **return value** is the QObjectPath of the new terminal

### sendText
* **text** is the text that will be entered into the terminal at the current cursor position.<br>
This can be used to remote control the process inside the terminal but must be used with outmost care and reluctance as there's typically no way of knowing the internal state of the client
