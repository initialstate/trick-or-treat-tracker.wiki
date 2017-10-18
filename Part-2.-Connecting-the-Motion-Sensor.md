![pi zero w motion circuit](https://cloud.githubusercontent.com/assets/10930201/24474828/8510a5ca-1493-11e7-8ec9-34ef4d3cdb3b.JPG)

# Prepare the Pi
Now it's time to connect our sensor! **Before you do anything, _power down the Pi_.** You can shutdown the Pi from the GUI menu or from the command line with:
```
sudo -h shutdown now
```

In order to actually use the GPIO connections on the Pi, you are going to need to solder a header (or just a couple pins or your actual tie lines) on. Adafruit has a [fantastic guide on header options](https://learn.adafruit.com/introducing-the-raspberry-pi-zero/gpio-header-options). I chose to use a [2x20 Female Socket Header](https://www.adafruit.com/products/2222).

Here is a great video on soldering headers: [https://www.youtube.com/watch?v=8N18lIL3Uwk](https://www.youtube.com/watch?v=8N18lIL3Uwk)

# Connect the Sensor
Time to connect our sensor to the Pi! I had several [Grove motion sensors](http://wiki.seeed.cc/Grove-PIR_Motion_Sensor/) around, so I needed 3 [female-to-male tie lines](https://www.adafruit.com/products/1953). If you are using a [non-Grove motion sensor](http://www.robotshop.com/en/adjustable-pir-motion-sensor.html), you will need [male-to-male tie lines](https://www.adafruit.com/products/1956).

![pi zero w motion pinout](https://cloud.githubusercontent.com/assets/10930201/24475458/85b2e9fa-1495-11e7-8277-81362e49fde6.JPG)

Here is the reference pinout for the Pi Zero W (kindly provided by CanaKit). Our sensor requires that we connect it to 3.3V power, ground, and a general purpose input/output (GPIO) pin.

I connected my sensor like so to GPIO 23:

<p align="center">
<img width="70%" src="https://cloud.githubusercontent.com/assets/10930201/24476427/ceaaddc2-1498-11e7-8532-3a819be4e846.png">
</p>

> The case you see is part of the official [Raspberry Pi Zero case](https://www.raspberrypi.org/products/raspberry-pi-zero-case/). I highly recommend it!

Now on to actually communicating with our sensor!

[<< Part 1: Setting up the Pi Zero W](Part-1.-Setting-Up-the-Pi-Zero-W) - [Part 3: Creating Your Dashboard >>](Part-3.-Creating-Your-Dashboard)