## Overview

### Fields
* `Presets` - List of presets for the Controller to use.
* `Audio Source parent` - This is the Patent of all of the Audio Sources. **You MUST have 1 Audiosouce per Sample in your Preset.**
* `Preset` - What preset for the Controller to use by Default.
* `Octave Offset` - The Octave offset is used to line the controller up properly with your MIDI controller. This should be 3 in most cases.
* `Do Fade` - Toggles if the notes fade out on key up. Does not work if End Note is Off.
* `Fade Start` - The second in the recorded sample that the note ends and the fade should start.
* `End Note` - Toggles if the notes stop on key up.
* `Owner Out_TMP` [optional] - Displays who's the current Owner of the Controller Using TextMeshPro.
* `Owner Out` [optional] - Displays who's the current Owner of the Controller.
* `Preset Out_TMP` [optional] - Displays the current preset of the MIDI Controller using TextMeshPro.
* `Preset Out` [optional] - Displays the current preset of the MIDI Controller.
* `Debug Out` [optional] - Displays Debug data.

## Setting Up a New Controller