# The installation notes are for a computer running recent Fedora or Ubuntu software.

Get the source code from the github directory

    git clone https://github.com/kevin-allen/ktan.git

Install the gtkmm30-devel package for your computer. 

* Fedora: `yum install gtkmm30-devel.x86_64` 
* Ubuntu: `sudo apt-get install libgtkmm-3.0`

Go into the source directory and build ktan: 

    cd ktan
    ./autogen.sh
    ./configure 
    make
    sudo make install

Then you should be able to run ktan by opening a terminal and running the `ktan` command.
