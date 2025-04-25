You can add multiple actions to a command.

# OSC Actions
### OSC Path
The OSC Path is the path where your avatar stores the variable you want to edit. This is the parameter name you define in the Unity editor when creating toggles. Since you might be using a public avatar or don't know what your parameter is called, you can search for parameters by typing the most probable name into the input field, and it will suggest all available parameters that contain the input text. Parameters don't have to be named the same way they are named in the radial menu, so if you can't find a "hat" parameter, you might want to search for "cap" or something similar. 

For the more advanced, every VRC OSC endpoint should work, not limited to avatars. For example /input/. There is just no parameter suggestions.

### Value
The value input is the value the selected parameter will be set to when the command is triggered. For boolean's (normal toggles), 0 is off and 1 is on. Floats (the ones where you get a radial number selection) can be set between 0 and 1. So if you have it set to 0.5, it corresponds to 50% in the radial menu. 


### Toggle? 
Allows you to toggle a bool. So if the parameter you selected is a boolean, you can enable Toggle, and it will switch between 0 and 1 when the command is Triggered. This won't work for floats and ints. 

### Delay
Allows you to specify a delay in seconds. The action will be executed after the specified delay. Use this, for example, if you want to have an object in game enabled for only a couple of seconds. Make an action that enables it immediately and a second one that disables it with a specified delay.


### Tipp
If you want to switch between different toggles in the game, create multiple commands, one that disables all the items you want to disable and toggles the one you want to enable. And other ones that also disable every toggle except the toggle that should be enabled when that command is triggered, which should be set to toggle. This allows you to switch between these toggles, and if you want to completely disable all the Toggles, you just need to say the last command again.

# Chatbox Actions

### Text
Enter the text that should be displayed in the chatbox here. The maximum length allowed per VRChat is 144 charakters.

### Delay
As with OSC Actions, this just writes to the chatbox after the specified delay.


# Broken config
This shouldn't happen, since I check if legacy commands still work in new versions but just in case:
If the program crashes on startup after you changed something, go into the program folder and delete commands.json and settings.json
The standard path is: %AppData%\Local\VoiceToOSC  
!!! This deletes your commands/settings !!!