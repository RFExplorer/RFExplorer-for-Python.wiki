This example shows how easily you can drive a RF Explorer IoT module using the Python library. 
This is a very simple, “Hello World” equivalent example to understand how RF Explorer Python library works.

## What it does

Initializes the RF module, then request configuration details and check for peak signal value in Amplitude and Frequency within the default RF scanning range.

It keeps scanning for 10 seconds then program automatically close.

## How to run it

* Use the official Raspberry Pi image from [RF Explorer download page](http://www.rf-explorer.com/IoT)
* Install latest RF Explorer Python libraries - [details here](https://github.com/RFExplorer/RFExplorer-for-Python/wiki/Installing-RFExplorer-Python-library)
* Download the example from [GITHUB repository link](https://github.com/RFExplorer/RFExplorer-for-Python/tree/master/Examples_IOT)

Open a terminal in your Raspberry Pi and run

>     cd RFE_IoT/py3/examples
>     sudo python3.5 RFE_Example_IoT_1.py

**Note** you must run all python code in Raspberry Pi as superuser, otherwise the internal Raspberry Pi digital pins cannot be updated as required. This is a specific requirement from Raspberry Pi drivers, not RF Explorer.
If you forget to use sudo, you will get some error message like this: _Error importing RPi.GPIO!  This is probably because you need superuser privileges.  You can achieve this by using 'sudo' to run your script_

## Expected results

As depicted below, you will get automatic connection to the IoT board using /dev/ttyAMA0 UART from the Raspberry Pi.

* Firmware version embedded into the RF Explorer IoT module
* Active connection at 500,000 baud
* RF Explorer IoT Device serial number
* Receiving data scan, with 10 seconds activity displaying default range. For the sake of simplicity, this example does not change default settings defined as 1.180 – 1.220GHz.

![](http://j3.rf-explorer.com/images/stories/RFExplorer/IoT/Python_Example_1_IoT.png)

## Detailed source code description

The RF Explorer IoT module is first reset by hardware using 

`objRFE.ResetIOT_HW(True)`

The serial port is automatically detected by using `SERIALPORT = None` as the first argument of `objRFE.ConnectPort(SERIALPORT, BAUDRATE)` call. By specifying a explicit port name, the library will not use autodetection but will try to connect to the specified port instead.

The call to `objRFE.SendCommand_RequestConfigData()` makes the RF Explorer IoT module to send configuration back, and start the sweep scan process. You should see the green activity LED of the RFE IoT MWSUB3G module blinking at the scan speed.

The final step is completed with a while loop, running for 10 seconds (although you can easily change that to run forever, or for a different timeframe)

