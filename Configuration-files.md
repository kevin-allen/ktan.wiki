You can use configuration files to control some settings of ktan. The instructions in the files will overwrite the default settings. These files should be located in your home directory.

# ktan.recording.channels
Put one channel per line and this will be your the default recording channels. The order of the channels in this file is not important. The channels are saved in the `.dat` ascending order.

# ktan.file.base
You can but the default file base for the file being recorded. This is usually the name of the subject.

# ktan.oscilloscope.group.channels
You can but the default channels to display on each group of the oscilloscope. The file should have two columns: group channel. For example to add channel 1 to group 2, you add the line `2 1` to the file.

# ktan.max.recording.time
This is a file containing the maximum recording time of a single .dat file. The time is in minutes.

# ktan.dac.output
You can set up to 8 channels that will be fed into the digital-to-analog (DAC) output of the Intan Evaluation Board. List the channels you want, one channel per line. If the file is not present, the DAC outputs are disabled.


# change configuration files between subjects
There is a program to quickly change the configuration files used by ktan. The trick is to create a series of file for each animal. For example ktan.recording.channels.ka199, ktan.file.base.ka199, etc. Then you run `ktanCopyUserConfig.sh ka199`. This will copy ktan.recording.channels.ka199 to ktan.recording.channels. If you restart ktan, you will have the new default values.
