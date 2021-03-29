This page is going to go over how to set up the sounds the MIDI controller is going to use.

The script `MIDIsamples` is used for holding the controller's sounds. Multiples can be used to make different presets that can be swapped out at any time.
The script can hold any number of sound samples that can be used for the Controller, However 61 samples are recommended since the Desktop Keyboard was designed to use 61.

![](https://github.com/VrcUdon/MIDIController/blob/main/.github/WIKIpictures/MIDIsamples.PNG?raw=true)

There are only 2 fields on this script.
* `Preset Name` - Preset name is used to automatically label the Preset button to it's chosen Preset. 
* `Samples` - This is the Array the holds the Audio clips.

