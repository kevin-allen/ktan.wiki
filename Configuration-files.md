You can use configuration files to control some settings of ktan. The instructions in the files will overwrite the default settings. These files should be located in your home directory.

# ktan.recording.channels
Put one channel per line and this will be your default recording channels

# ktan.file.base
You can but the default file base for the file being recorded. This is usually the name of the subject.

# ktan.oscilloscope.group.channels
You can but the default channels to display on each group of the oscilloscope. The file should have two columns: group channel. For example to add channel 1 to group 2, you add the line `2 1` to the file.

# ktan.max.recording.time
This is a file containing the maximum recording time of a single .dat file. The time is in minutes.