Welcome to the synth_mapping_helper wiki!

See [Installation and Usage on Windows](Installation-and-Usage-on-Windows) to learn how to use this on Windows (even without having to use the command line).

If you are comfortable with the command line, you just need to install Python 3 (3.9 or later) and run `pip3 install --upgrade synth_mapping_helper`. Then you can run the tool from anywhere via `python3 -m synth_mapping_helper.cli -h`.

See the [Glossary](Glossary) for info on how we handle coordinates and the different game objects.

I recommend you look at all pages at least briefly, there are *a lot* of options and most are too complex to explain sufficiently in a single line.  
Also you may want to try out features on a dedicated test map first, as undo in the editor works *most* of the time, but not *every* time.

These options are supported **in the order they are listed** (alternative below):

1) [Pre-Processing](Pre--and-Post-Processing-Options#pre-processing-options)
    * [Change BPM](Pre--and-Post-Processing-Options#change-bpm)
    * [Delete Everything Not Matching Filter](Pre--and-Post-Processing-Options#delete-everything-not-matching-filter)
    * [Connect Single Notes Into Rails](Pre--and-Post-Processing-Options#connect-single-notes-into-rails)
    * [Merge Rails](Pre--and-Post-Processing-Options#merge-rails)
    * [Change Note Type](Pre--and-Post-Processing-Options#change-note-type)
    * [Swap Hands](Pre--and-Post-Processing-Options#swap-hands)
    * [Change Wall Type](Pre--and-Post-Processing-Options#change-wall-type)
    * [Spawn object](Pre--and-Post-Processing-Options#spawn-object)
2) [Rails](Rail-Options)
    * [Interpolate](Rail-options#interpolate)
    * [Shorten Rails](Rail-options#shorten-rails)
    * [Spiral](Rail-options#spiral) (and zigzags)
    * [Spikes](Rail-options#spikes) (aka Buzz-Rails)
3) [Movement](Movement-Options)
    * [Scaling](Movement-options#scaling) (also does reversing/mirroring with the right input)
    * [Rotate](Movement-options#rotate)
    * [Offset](Movement-options#offset) (aka move/translate)
        * Can also be used to fix the positions of walls being different between editor and game
    * [Outset](Movement-options#outset)
    * [Stacking](Movement-options#stacking) (aka cloning/tiling)
    * [Autostacking](Movement-options#autostacking)
    * [Following Notes](Movement-options#following-notes) (eg. stacking wall art along to the notes/rails)
    * [Random Offset](Movement-options#random-offset)
    * [Random Rotation](Movement-options#random-rotation)
4) [Post-Processing](Pre--and-Post-Processing-Options#post-processing-options)
    * [Create parallel patterns](Pre--and-Post-Processing-Options#create-parallel-patterns)
    * [Split Rails](Pre--and-Post-Processing-Options#split-rails)
    * [Convert Rails Into Single Notes](Pre--and-Post-Processing-Options#convert-rails-into-single-notes)
    * [Snap Single Notes to Rails](Pre--and-Post-Processing-Options#snap-single-notes-to-rails)
    * [Keep Selection Alignment](Pre--and-Post-Processing-Options#keep-selection-alignment) (else selection start snaps to first note/wall)

If you want to execute them in a **different order**, you must do it in different commands (ie different lines in an action file).

There are also [miscellaneous options](Miscellaneous-Options) which do not fit anywhere:

* [Start with empty data](Miscellaneous-Options#start-with-empty-data) (instead of read from the clipboard)
* [Use Original JSON](Miscellaneous-Options#use-original-json) (so you don't have to undo/copy again for trying different parameters)
* [Filtering](Miscellaneous-Options#filtering) (most options can be applied to specific note/wall types only)
* [Mirror operations for the left hand](Miscellaneous-Options#mirror-operations-for-left-hand) (works on most things, including spirals/spikes)

Note that this wiki may be incomplete (Last updated for Version 1.3.0), and you may need to refer to the help command (`show_help.bat` or `-h` parameter) for more up-to-date information.