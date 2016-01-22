# Preface

I have built a dew shield that both fits well on my LX200 telescope and has temperature control. The dew shield design is an improved one that was inspired by [T.J. Nelson](http://randombio.com/dewshield.html). The cool thing about this shield is that it is insulated and has metallic shells. The insulation slows down the cooling of the air trapped in the dew shield while the outer silver shell reduces radiative cooling. In principle, the longer the air stays warm and above the dew point, the longer the scope is free from dew.

Even without the temperature controller, the dew shield is, IMO, quite good. But to extend viewing indefinitely into the night, or before fog rolls in, or when it starts raining or snowing because the ambient temperature is below dew point, the _coup de grace_, that makes this the _Ultimate Dew Shield_ is the integrated temperature controller.

The temperature controller that I have built measures the ambient temperature and the dew point (with a humidity sensor) to ensure that the measured temperature within the dew shield is always above the dew point. I built the controller around an [Arduino Pro Micro](https://www.sparkfun.com/products/12640) that takes in all the sensor data and calculates the amount of heat needed to keep the dew shield temperature at the required level. I have documented how I made the control loop in the document [Analysis of the temperature control loop](https://github.com/cytan299/ultimate_dew_shield/blob/master/writeup/control_loop.pdf) (to be uploaded).

![Ultimate Dew Shield](https://github.com/cytan299/ultimate_dew_shield/blob/master/wiki_pics/IMG_2454.jpg)

# Control Loop Performance

In this section, I will show the accuracy of the temperature control loop. I have set the controller to keep the dew shield temperature (Tinside) to be 2 degC above the ambient temperature (Toutside). From this plot, you can see that the loop error is always less than 0.5 degC after the loop catches up to the required temperature after about 500 s.

![Control Loop Performance](https://github.com/cytan299/ultimate_dew_shield/blob/master/wiki_pics/track_results1.png)

I have designed the control loop to have a +/- 5 degC accuracy which it clearly meets.


# Guides for building the Ultimate Dew Shield

Here are the guides that I have written for building the dew shield and the electronics of the controller

* **Dew Shield** [assembly manual](https://github.com/cytan299/ultimate_dew_shield/tree/master/howto/dew_shield.pdf)
* **Controller** [build guide] (https://github.com/cytan299/ultimate_dew_shield/tree/master/howto/controller.pdf)

# Operating the temperature controller

I have made the controller really easy to operate: just add power (5 V at 3 A) in and set up the offset temperature `dTs` above the ambient and dew point temperatures with the pot. `dTs` has the following effect:

`Tinside = Toutside + dTs` when `Toutside > Tdewpoint` 

or

`Tinside = Tdewpoint + dTs`when `Toutside < Tdewpoint`

where `Tinside` is the temperature inside the dew shield, `Toutside` is the ambient temperature outside the dew shield, and `Tdewpoint` is the dew point temperature.

I would suggest that `dTs = 2` degC because from experiments that I have done `dTs = 5` degC causes turbulence and the images would move around.

As for the push button, it toggles between full information display and minimum information display.

The cabling of the controller is shown below:

![Controller cabling](https://github.com/cytan299/ultimate_dew_shield/blob/master/wiki_pics/cabling.png)

I have shown a USB cable connected to the controller. This is unnecessary unless you want to collect data from the controller. The output data has the following format:

`Time(ms) dTerr(degC) Toutside(degC) Tinside(degC) Tdewpoint(degC) Humidity(%) PWM`

where
* `Time` is the time in ms since the controller started up.
* `dTerr` is the control loop error in degC.
* `Toutside` is the temperature outside the dew shield, i.e. ambient temperature, in degC.
* `Tinside` is the temperature inside in degC the dew shield.
* `Tdewpoint` is the dew point temperature in degC calculated from `Toutside` and the relative humidity.
* `Humidity` is the relative humidity in % measured by the humidity probe.
* `PWM` is the pulse width modulation factor. 0 means no power is sent to the heaters while 255 means the heaters are on 100% of the time.

### Capturing the data

On a Mac, it is trivial to collect the data. First, you have to connect a USB cable from the controller to the Mac with the controller **off**. After powering the controller, you must locate the serial port where the controller is connected on the Mac. It should be called something like `/dev/cu.usbmodem1D112` or similar, then executing the following on a console will write the data to a file called `data.dat` and to stdout

`cat /dev/cu.usbmodem1D112 | tee data.dat`

## Graphics display

I think the coolest thing about the _Ultimate Dew Shield_ besides the dew shield is the graphics display of the temperature controller. There are two display modes:

* The first mode is the full information display and is refreshed once per second. The parameters that it displays are labelled in the picture below:

![Full graphics display](https://github.com/cytan299/ultimate_dew_shield/blob/master/wiki_pics/displayB.png)

* The second mode is the minimum information display. In this mode, only one line is displayed. The parameters on this line are cycled once per second.

![Minimum Graphics display](https://github.com/cytan299/ultimate_dew_shield/blob/master/wiki_pics/IMG_2501.jpg)

# Copyright
All the software, documentation, hardware that I have written is
copyright 2016 C.Y. Tan.

All software is released under GPLv3

All documentation is released under Creative Commons
Attribution-ShareAlike 3.0 Unported License or GNU Free
Documentation License, Version 1.3

All hardware is released under CERN Hardware Open License v1.2

