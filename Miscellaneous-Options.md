# Miscellaneous Options

Options that do not fit anywhere else.

## Use Original JSON

`--use-original`

By default the tool will modify the clipboard data, so when you want to test several variants of the same operation, you would have to undo the paste in the editor and copy the original pattern again.

By specifying `--use-original`, the tool will instead load the "backup" it created before the first operation. This is passed along in the JSON and will be kept no matter how many operations you apply to the clipboard. The editor will simply ignore the extra data.

This way you can just copy the pattern once, and then keep running the tool with `--use-original`, so you can paste, modify parameters, paste, modify, ... without having to undo or copy again.

Note: When You have a multi-step process (ie multiple lines in an action file), only add `--use-original` to the first one. Else it reload the backup, discarding the changed made by the previous steps.

## Filtering

`-f <note_or_wall_type1> <note_or_wall_type2>` or `--filter-types <note_or_wall_type1> <note_or_wall_type2>`  
and optionally 
`--invert-filter`

Most operations support this filter and will only affect the given types.

When you specify `--invert-filter`, it will affect everything *except* the given types.

See the Glossary for the [note](https://github.com/adosikas/synth_mapping_helper/wiki/Glossary#notes) and [wall](https://github.com/adosikas/synth_mapping_helper/wiki/Glossary#walls) type names this tools uses. 

For some operations the order of this filter will also affect the result, ie when converting note types it will affect which note takes precedence when multiple notes would occupy the same time slot.