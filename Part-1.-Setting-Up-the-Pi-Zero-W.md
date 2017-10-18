![pi zero w](https://cloud.githubusercontent.com/assets/10930201/24459564/7c3e0d02-1461-11e7-841e-16df308efaf2.JPG)

# SD Card Setup
Getting your Pi Zero W up and running is incredibly easy. I suggest starting off with a fresh Raspbian image, which you can download here: [https://www.raspberrypi.org/downloads/raspbian/](https://www.raspberrypi.org/downloads/raspbian/)

The I also suggest using Pi Filler to install the image on an SD card (4GB or greater): [http://ivanx.com/raspberrypi/](http://ivanx.com/raspberrypi/)

# Starting the Pi
**Headless Setup**

If you want to setup your Pi Zero W _without using a screen and keyboard_, you should follow the instructions for a headless setup here: [https://davidmaitland.me/2015/12/raspberry-pi-zero-headless-setup/](https://davidmaitland.me/2015/12/raspberry-pi-zero-headless-setup/)

**GUI Setup**

If you're fine with using a screen and keyboard, you will need the following:
* Screen with HDMI input
* [Micro HDMI to HDMI adapter](https://www.amazon.com/HDMI-Female-Micro-Male-Adapter/dp/B004PP86LQ/) & [HDMI cord](https://www.amazon.com/AmazonBasics-High-Speed-HDMI-Cable-Standard/dp/B014I8SSD0/) _or_ [Micro HDMI to HDMI cord](https://www.amazon.com/dp/B014I8TVLI/)
* [Bluetooth/Wireless Keyboard & Mouse](https://www.amazon.com/Portable-Wireless-Bluetooth-Keyboard-Stainless/dp/B017QZ483G/)
* [Micro USB to USB adapter](https://www.amazon.com/CHENYANG-Ultra-Adapter-Connector-Tablet/dp/B015GZOHKW/)

I already had all of these things because of the Pi Zero, so hopefully you will too!

Plug everything in and power on your Pi. You should see a raspberry pop up on whatever screen you're using, followed by scrolling text.

> Note: I'm not sure if it was just my setup, but my HDMI refused to work while my USB dongle for my keyboard was plugged in. I got around this by turning on the Pi while **only the HDMI was plugged in** and only plugging in the USB dongle _after_ I saw the Pi start outputting to my screen.

# Connecting to WiFi
**Headless**

See [Step 3](https://davidmaitland.me/2015/12/raspberry-pi-zero-headless-setup/) if you haven't already done it.

**GUI**

Once you're looking at your Pi's GUI, connecting to WiFi is as simple as clicking the little sliders with red x's to the right of the bluetooth symbol in the top menu bar. Select the network you want to join and enter the password. You should be good to go!

You can now either continue working on your Pi directly or SSH into your Pi using your new IP address. 

# Setting up SSH

### Step 1: Get IP Address of Pi
**Headless**

Go to your Pi’s command prompt by clicking on the LXTerminal icon at the top toolbar. Enter the command:

```
$ hostname -I
```

> **Bash Beginner Tip**: The `$` sign in the command above denotes the start of a bash command, you don't actually type this when typing in bash. In fact, if you look at your raspberry pi's terminal or your other machine's terminal, you'll see the dollar sign is already to the left of the cursor. If you ever see a `#` instead of a dollar sign before the bash command, it means that the current bash context has elevated, super user privileges, similar to prefixing each command with `sudo`.

The IP address will be returned to the screen.

**GUI**

Hover over the WiFi symbol in the top menu bar.

### Step 2: Setup SSH on Pi

We will be using the `ssh` protocol to communicate with our Pi over the local network. First we have to enable SSH on our Pi.

> SSH stands for Secure Shell and allows us to remotely log into our Pi and run commands.

**Headless**

See the [Update under Step 3](https://davidmaitland.me/2015/12/raspberry-pi-zero-headless-setup/).

**GUI**

Click on the Menu button in the left corner of the top toolbar. Select **Preferences** -> **Raspberry Pi Configuration** and click on the "Interfaces" tab. Check "Enabled" next to "SSH" and click OK. 

SSH should now be enabled!

### Step 3: Setup SSH on PC

If you're on Linux of Mac, the `ssh` tool comes standard. If you're on Windows, you'll need a client. We recommend [PuTTY](http://www.putty.org/) which can be downloaded from putty.org.

### Step 4a: (Lunix/Mac) SSH

#### a. Open a Terminal
On your laptop, open up your favorite terminal (if you don't have a favorite, just use the built in Terminal app).

#### b. SSH
Enter the command (replace `<ip_address>` with the IP address of the pi):

```
$ ssh pi@<ip_address>
```

This will attempt to connect to your Pi using the specified IP address and login with the username ‘pi’. 

#### c. Accept fingerprint
The first time you login to your Pi, you will receive a message similar to the following:

```
$ ssh pi@10.1.101.91
The authenticity of host '10.1.101.91 (10.1.101.91)'
 can't be established. RSA key fingerprint is
 b2:03:15:12:71:f2:6c:5c:2e:82:69:cc:5c:e8:81:54. Are
 you sure you want to continue connecting (yes/no)?
```

Enter `yes`, then enter your password. 
> The default password is `raspberry` for a new Pi.
> The default admin username is `pi`

After you get here, you can skip to **After connecting**.

### Step 4b: (Windows) SSH with PuTTY

#### a. Install PuTTY
If you do not have PuTTY or a similar tty application for Windows, you'll need to install it from http://www.putty.org/

#### b. Configure PuTTY session
Start the `putty.exe` and in the "Host Name (or IP address)" we'll put the Pi's IP address. Leave the "Port" set to 22 (this is the default port for the SSH protocol). After configuring, click "Open".

![Putty Configuration](https://github.com/initialstate/piot-101/wiki/img/putty_config.png)

>image sourced from [adafruit](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-6-using-ssh/ssh-under-windows)

#### c. Accept fingerprint
If this is your first time connecting to the Pi from your computer, you'll see a Security Alert similar to the following asking you to verify and accept the Pi's RSA fingerprint. Click "Yes".

![Putty Security Alert](https://github.com/initialstate/piot-101/wiki/img/putty_warning.png)

>image sourced from [adafruit](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-6-using-ssh/ssh-under-windows)

#### d. Successful SSH
After connecting, you should see a terminal-like window similar to the following

![Putty Success](https://github.com/initialstate/piot-101/wiki/img/putty_connected.png)

>image sourced from [adafruit](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-6-using-ssh/ssh-under-windows)

### Step 5: After connecting
If successful, you will see something similar to the following on your screen:

```
Linux raspberrypi 3.18.5-v7+ #225 SMP PREEMPT Fri Jan 30 18:53:55 GMT 2015 armv7l

The programs included with the Debian GNU/Linux system are free software; the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent permitted by applicable law.
Last login: Wed Feb 25 22:24:20 2015 from 10.0.0.41
pi@raspberrypi ~ $
```

This means that you are now remotely connected to your Pi and ready to tell it what to do.

> **TIP**: The IP address of your Pi can change based on your router’s settings. If you try to SSH into your Pi and fail to get a connection, the Pi’s IP address may have changed. Aside from the methods for getting an IP address listed here, your router may have a built-in web server that you can log into to see the IP addresses of all connected devices. A short article that discusses different ways to discover your Pi’s IP address can be [found here](http://www.raspberrypi.org/documentation/troubleshooting/hardware/networking/ip-address.md).

[<< Introduction](Home) - [Part 2: Connecting the Motion Sensor >>](Part-2.-Connecting-the-Motion-Sensor)