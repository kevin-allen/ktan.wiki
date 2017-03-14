# Set default recording channels
You can set the default channels that will be recorded by creating a file called `ktan.recording.channels` and put it in the user home directory. The file should contain a list of channels that you want to record, one channel per line. Note that the order in which the channels are listed is not affecting the structure of the .dat file. In the .dat file, the channels appear from the lowest number to the largest number. The first channel is channel 0.

# Set default oscilloscope groups
You can set the channel groups of the oscilloscope by creating a file called `ktan.oscilloscope.group.channels` in your home directory. The file should contain 2 number per lines: group channel.

# Set default base name

You can also set the default base name for the files being recorded. Just put your base name into a file called `ktan.file.base` located into your home directory

    echo "mickey" > ~/ktan.file.base

# Set maximum recording time



# Change the recording channels once ktan is running
Just go in Edit/Recording preferences.