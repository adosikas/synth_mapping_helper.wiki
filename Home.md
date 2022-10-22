Welcome to the synth_mapping_helper wiki!

See [Installation and Usage on Windows](Installation-and-Usage-on-Windows) to learn how to use this on Windows (even without having to use the command line).

If you are comfortable with the command line, you just need to install Python 3 (3.9 or later) and run `pip3 install --upgrade synth_mapping_helper`. Then you can run the tool from anywhere via `python3 -m synth_mapping_helper.cli -h`.

See the [Glossary](Glossary) for info on how we handle coordinates and the different game objects.

These options are supported in the order they are listed:

1) [Pre-Processing](Pre--and-Post-Processing-Options#pre-processing-options)
2) [Rails](Rail-Options)
3) [Movement](Movement-Options)
4) [Post-Processing](Pre--and-Post-Processing-Options#post-processing-options)

If you want to execute them in a different order, you must do it in different commands (ie different lines in an action file).

There are also [miscellaneous options](Miscellaneous-Options) which do not fit anywhere.

Note that this wiki may be incomplete (Last updated for Version 0.7.2), and you may need to refer to the help command (`show_help.bat` or `-h` parameter) for more up-to-date information.