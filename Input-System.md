# Presentation

<img src="assets/Inputs_Window.png" style="vertical-align: bottom;">

This Window can be displayed both from a specific game `Inputs` settings or from the main window [Default Inputs](Main-GUI-Window#default-inputs) button.

| Item | Description | 
|-|-|
| [Category](#input-category) | <img src="assets/Inputs_Category.png" style="vertical-align: bottom;"> |  
| [Input](#input-element) | <img src="assets/Control_Empty.png" style="vertical-align: bottom;"> | 
| [Entry](#entry-element) | <img src="assets/Entry.png" style="vertical-align: bottom;"> | 
| Save | <img src="assets/Inputs_Save.png" style="vertical-align: bottom;"> | 
| Cancel | <img src="assets/Inputs_Cancel.png" style="vertical-align: bottom;"> | 

## Input Category

For each game, inputs are stored into 2 catégories: 
- SYSTEM INPUTS for cabinet unique buttons (`TEST`, `SERVICE`, `COIN`)
- PLAYER INPUTS for player dependent-inputs (`START`, `TRIGGER`)

Global input will also contain a custom virtual `EXIT` button to close/quit the game.   

## Input element

Each Input element represents a button or an axis in the game. 
All buttons can have multiple entries registered, whereas `AXES` Input element can only have one and unique. 

| Item | Description | 
|-|-|
|Expand/Collapse button|<img src="assets/icons/Empty.png" style="vertical-align: center;"> No entry has been added for that input.<br><img src="assets/icons/Retracted.png" style="vertical-align: center;"> At least one entry has been added for that input, but the group is collapsed. Click it to expand.<br><img src="assets/icons/Expanded.png" style="vertical-align: center;"> At least one entry has been added for that input. Click it to collapse the group.|  
|<img src="assets/icons/star.png" style="vertical-align: center;"><br>Default Value icon|  If displayed, this means that input already has at least one [Default Value](./Main-GUI-Window#default-inputs) set in the program.<br>Whether the Default Input contains plugged/unplugged/available devices is unknown.|  
|Input Name| All registered input entries will be displayed below|  
|<img src="assets/icons/Add.png" style="vertical-align: center;"><br>Add entry button|Click to add an entry for that Input.

## Entry element

| Item | Description | 
|-|-|
|Device Type|<img src="assets/icons/cursor.png" style="vertical-align: center;"> Regular mouse (relative positionning, will use window cursor position)<br><img src="assets/icons/keyboard.png" style="vertical-align: center;"> Keyboard device<br><img src="assets/icons/pistol.png" style="vertical-align: center;"> Mouse-based lightgun (Absolute positionning)<br><img src="assets/icons/game-controller.png" style="vertical-align: center;"> Joypad/Gamepad based device| 
|Entry description| Device name (when available) and selected button name |  
|<img src="assets/icons/Remove.png" style="vertical-align: center;"><br>Remove entry button|Click to remove the selected entry from the list for that Input |  

Grayed-out entries will be displayed when the corresponding hardware device is not found/unplugged from the system :  
<img src="assets/Missing_Entry.png" style="vertical-align: center;">
<br><br>
# BUTTON Input
They are designed to act as a cabinet/panel/game controller switch, and each button Input can have multiple entries.  
## Adding an entry

1. Click the "Add Entry" button <img src="assets/icons/Add.png" style="vertical-align: center;">
2. Press the desired button on the device

Repeat to add as many required Entry for each Input.
 
<br><br>
# AXES Input
They are designed to control the player aim/reticle and can only have one entry assigned (adding a new one will only result in overwriting the previous one.)  
Also, `AXES` is a unique Input element for both X and Y axes, meaning the same hardware device must be used to control X and Y positionning. 

## Adding an entry

`AXES` Input can only have one and unique Entry.  
Adding a new one will only result in overwriting the previous one.  

### Regular mouse
1. Click the "Add Entry" button <img src="assets/icons/Add.png" style="vertical-align: center;">
2. Move the desired source device. U-Shoot  will add it to the `AXES` entry if the device has compatible hardware interface.
3. Device name will simply be displayed and windows cursor position will be used.  

### Mouse-based Lightgun
1. Click the "Add Entry" button <img src="assets/icons/Add.png" style="vertical-align: center;">
2. Move the desired source device. U-Shoot  will add it to the `AXES` entry if the device has compatible hardware interface.
3. Device name will simply be displayed and Raw Input absolute positionning data will be read from the device.  

### Gamepad / Joystick / Analog HID device
1. Click the "Add Entry" button <img src="assets/icons/Add.png" style="vertical-align: center;">
2. Move the desired source device. U-Shoot  will add it to the `AXES` entry if the device has compatible hardware interface.
3. Device name will be displayed along with a <img src="assets/icons/settings.png" style="vertical-align: bottom;"> Settings icon.
4. Click this icon to configure [analog options](#analog-axes-settings)


# Analog axes settings
When selecting an Analog device as `AXES` controller, a <img src="assets/icons/settings.png" style="vertical-align: bottom;"> Settings icon becomes available in the Input entry.  
Clicking it will show this window :
<br><br>
<img src="assets/Analog_Settings.png" style="vertical-align: center;">
<br>
## Select X/Y Axis
When an analog device has many different available axes (multiple stick or potentiometers), use it to choose the corresponding one.  
Also, based on the hardware/software, it's possible to invert each axis (ex: mounted analog guns)

## Override Axis Calibration
Some analog devices (like arcade analog guns) have old potentiometer and do not allow to use the max range that should be available for X/Y axis.  
Checking the option will allow a manual calibration so that the real axis range will be used instead of the theorical one : 
- Check the option
- Press the `Start` button
- Move the controller as far as possible in each direction, MIN/MAX values should change accordingly
- Once done, click the `Stop` button and save.

Clicking the `Default` button will remove the manual calibration and use theorical MIN/MAX values