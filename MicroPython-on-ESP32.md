## Install esptool thonny on Ubuntu 20.04, to flash MicroPython firmware for ESP32

#Install esptool/thonny on Ubuntu 20.04, to flash MicroPython firmware for ESP32.
Since Thonny 3.2, MicroPython is supported officially (details). Now you can use Thonny as MicroPython IDE, including install MicroPython firmware on device.


Basically, install with command:
$ sudo apt install python3-pip <br>
$ pip3 install esptool <br>
$ sudo pip3 install thonny <br>
$ sudo apt install python3-tk <br>

#Download microPython firmware for SP32:
Visit https://micropython.org/download/esp32/.
esp32-idf3-20200805-unstable-v1.12-663-g9883d8e81.bin is used here.

Also add permission to user to access the USB port:
$ sudo usermod -a -G dialout <user> <br>
$ sudo chmod a+rw <port> <br>

Run Thonny:
$ thonny

Select MicroPython for ESP32:
Tools > Options... > Interpreter > (or Run > Select interpreter)
> Select MicroPython (ESP32) from the drop-down list.

Exeample of MicroPython script run on ESP32:
from machine import Pin <br>
from time import sleep <br>
led = Pin(2, Pin.OUT) <br>
while True: <br>
  &emsp;led.value(1) <br>
  &emsp;sleep(0.4) <br>
  &emsp;led.value(0) <br>
  &emsp;sleep(0.4) <br>
  &emsp;led.value(1) <br>
  &emsp;sleep(0.4) <br>
  &emsp;led.value(0) <br>
  &emsp;sleep(0.4) <br>
  &emsp;led.value(1) <br>
  &emsp;sleep(0.4) <br>
  &emsp;led.value(0) <br>
  &emsp;sleep(2.0) <br>
