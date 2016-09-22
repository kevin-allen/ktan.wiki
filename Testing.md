Here is a list of different tests that were run with ktan. It is used as a working document to keep track of what has or has not been done. They can also be run on a new installation to make sure it is stable.

# Test 1: Long duration ktan recording

* Test if the program is stable by recording for 8 hours. On an Dell Optiplex 980 running Ubuntu 16.04 LTS. ktan is run from one terminal. A second terminal is used to control the recording. The following code was run.

Terminal 1

    cd
    seq 0 32 > ktan.recording.channels
    ktan > out 2>&1

Terminal 2

    for i in `seq 1 24`; do echo $i ; ktanStartStop start_rec; sleep 19m ; ktanStartStop stop_rec; sleep 1m ;done

  * With 32 channel amplifier: done
  * With 64 channel amplifier: done
  * With 2 x 16 channel amplifiers: done

# Test 2 ktan and positrack together

Terminal 1

    ktan

Terminal 2

    positrack

Terminal 3

    for i in `seq 1 24`; do echo $i ; ktanStartStop start_rec; sleep 2s; positrackStartStop start_tracking; sleep 19m ; positrackStartStop stop_tracking; sleep 2s; ktanStartStop stop_rec; sleep 1m ;done

* With 2 x 16 channel amplifiers: done, number of ttl pulses from positrack in .dat files matches the length of the positrack file.

# Test 3: ktan with positrack control with a remote desktop

On the recording computer running Ubuntu, install the thinlinc server. On a second computer, install a thinlinc client. 
Restart the recording computer. From the client computer, start the thinlinc client to get remote access to the recording computer.

Then from a second computer I ran Test 2.

* With 2 x 16 channel amplifiers: done.

