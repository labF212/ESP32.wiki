Welcome to the ESP32 wiki!

# How to Install ESP32 to Arduino IDE on Ubuntu 20.04
Source page: https://arduino-er.blogspot.com/2020/06/install-esp32esp8266-to-arduino-ide-on.html

## Install JDK (OpenJDK) on Ubuntu 20.04 
Install from Oracle on Ubuntu 20.04

**Note:** Replace 14.0.1 for the most recent number (example: 14.0.2)

- Visit https://jdk.java.net/ to download latest JDK of Linux/x64, currently openjdk-14.0.1_linux-x64_bin.tar.gz 

- Extract the downloaded file: <br>
$ tar -zxvf openjdk-14.0.1_linux-x64_bin.tar.gz

-  Create a folder in /opt/java where jdk will be stored. <br>
$ sudo mkdir -p /opt/java

- Move the extracted folder to /opt/java <br>
$ sudo mv jdk-14.0.1 /opt/java

- Set default java and javac using update-alternatives: <br>
$ sudo update-alternatives --install /usr/bin/javac javac /opt/java/jdk-14.0.1/bin/javac 1 <br>
$ sudo update-alternatives --install /usr/bin/java java /opt/java/jdk-14.0.1/bin/java 1 <br>
$ sudo update-alternatives --config javac <br>
$ sudo update-alternatives --config java <br>

# Install ESP32/ESP8266 to Arduino IDE on Ubuntu 20.04, with setup Pythton & serial
After install JDK (OpenJDK) and Arduino IDE on Ubuntu 20.04, you can add support of ESP32 (or ESP8266).

May be you will be with Python 2 related error of:
exec: "python": executable file not found in $PATH
ModuleNotFoundError: No module named 'serial'

In 20.04 LTS, the python included in the base system is Python 3.8. Python 2.7 has been moved to universe and is not included by default in any new installs.

Menu > File> Preferences
Enter the url in the "Additional Board Manager URLs":
https://dl.espressif.com/dl/package_esp32_index.json (for ESP32)
http://arduino.esp8266.com/stable/package_esp8266com_index.json (for ESP8266)

To enter more than one URL, separate it with a comma.

Menu > Tools > Board > Boards Manager…
Search and install ESP32 (or ESP8266)

When you build your code for ESP32/ESP8266, if you report with error of :
exec: "python": executable file not found in $PATH

It's because Python 2 is not installed on Ubuntu 20.04. You can create a symlinks /usr/bin/python to python3 by installing python-is-python3.

$ sudo apt install python-is-python3

Optionally, you can prevent Python 2 from being installed as a dependency of something in the future:

$ sudo apt-mark hold python2 python2-minimal python2.7 python2.7-minimal libpython2-stdlib libpython2.7-minimal libpython2.7-stdlib

Then you may be report with error:
ModuleNotFoundError: No module named 'serial'

Because pyserial is not installed in Python 3 by default. Install with pip:

$ sudo apt install python3-pip <br>
$ pip3 install pyserial

Additionally, if you cannot download your code to board caused by:
avrdude: ser_open(): can't open device "/dev/xxx": Permission denied

Add permission to your user:

$ sudo usermod -a -G dialout <username> <br>
$ sudo chmod a+rw /dev/xxx

