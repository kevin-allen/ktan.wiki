# ktan output files

## `dat` files

The electrophysiological signals are saved in a `dat` file. This is a binary file with 16 bits per data point. Each data point is represented as a short integer. This limits the range of values from -32768 to 32767. Normally, the files contain data from several recording channels (from 1 to 128) for a series of samples at equal time intervals (generally 20 kHz). In the file, the data from each sample are stored together. For example, if one is recording 4 channels for a during of 3 samples, the binary file would look like this:

sample0_channel0
sample0_channel1
sample0_channel2
sample0_channel3
sample1_channel0
sample1_channel1
sample1_channel2
sample1_channel3
sample2_channel0
sample2_channel1
sample2_channel2
sample2_channel3

This organization dictates how the raw data files will be read by other programs.

You can select which channels are saved using the `ktan.recording.channels` file. The order of channels is always the same. They are saved in ascending order, from 0 to 128, irrespective of the order you might put in the `ktan.recording.channels` file. If a channel is not in `ktan.recording.channels`, it will not be in the .dat file.

The display (oscilloscope) of ktan is not affecting the channels that are saved by ktan. You can add or remove channels from the oscilloscope and it will have no effect. The content of the `ktan.oscilloscope.group.channels` has no effect on which channels are saved.


## `vhdr` files

This header file is a text file. The `vhdr` file gives you information about the program used for recording, the sampling rate, the channels recorded, etc.