**gpie-remote** allows you to control your Linux PC remotely from your cellphone or tablet. You can easily adapt it to your needs. Only some basic HTML and BASH scripting knowledge is required.

The current version uses: *Apache*, *Gnome-Pie*, *xdotool* and *ccsm*, but only a web server and *xdotool* are needed.

To use, just open a web browser in your phone or tablet and type de IP address of your computer.

# Tabs

### keyboard tab

![Keyboard tab](https://github.com/gabdub/gpie-remote/blob/master/screenshots/keyboard_tab.png)

### mouse tab

![mouse tab](https://github.com/gabdub/gpie-remote/blob/master/screenshots/mouse_tab.png)

### media tab

![Media tab](https://github.com/gabdub/gpie-remote/blob/master/screenshots/media_tab.png)

### close tab

![Close tab](https://github.com/gabdub/gpie-remote/blob/master/screenshots/close_tab.png)

# Keyboard tab info

The row under the tab selector allows to run or activate: Thunderbird, Firefox, Google-Chrome and open a pie with the running applications.
The next row allows to open two different pies to run some applications.

![Keyboard 1](https://github.com/gabdub/gpie-remote/blob/master/screenshots/keyboard_tab1.png)

Some buttons have special functions for the web browser and also to run some commands (like "top") and show the text response.
The text typed in the text field is re-typed in the computer when the "go" button (in the phone) is pressed.

![Keyboard 2](https://github.com/gabdub/gpie-remote/blob/master/screenshots/keyboard_tab2.png)

# Mouse tab info
The mouse can be moved relative to the current position or absolute to the screen. Currently there is no drag support because of the limitations in cellphone browsers.
To use the zoom in/out functions you must configure it in **ccsm** as shown in the picture.

![Mouse 1](https://github.com/gabdub/gpie-remote/blob/master/screenshots/mouse_tab1.png)

# Media tab info
Open Clementine music player and send some multimedia keys.
See available media keys at: http://wiki.linuxquestions.org/wiki/XF86_keyboard_symbols

# Script call sequence
This picture briefly shows the call sequence when a button is pressed.

![Script flow](https://github.com/gabdub/gpie-remote/blob/master/screenshots/script_flow.png)
