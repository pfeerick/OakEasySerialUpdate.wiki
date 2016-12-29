## On Windows
Double click on `update.bat` - when prompted enter the COM port of the USB-Serial adapter you have connected. (You can find this in device manager). You need to enter the complete name of the port, not just the number… i.e. COM3, not just 3.

## On OSX/Linux
Open a command line in that folder and execute the following commands:

`chmod +x update`
and then

`./update`

When prompted enter the path of the USB-Serial adapter you have connected - ex: /dev/ttyUSB0. (dmesg | grep ttyUSB should tell you the name)

If you receive an error message similar to the below message, you need to install python serial (sudo apt-get install python-serial is the typical command line install command).

    Traceback (most recent call last):
      File "esptool.py", line 22, in <module>
        import serial
    ImportError: No module named serial