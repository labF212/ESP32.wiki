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


