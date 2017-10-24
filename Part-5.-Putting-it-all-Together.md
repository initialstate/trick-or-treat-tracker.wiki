# Run the Script from Boot

We're going to want to start our script as soon as we power on the Pi since our only control over it will be the power button on our portable power bank. Lucky for us, this is super easy!

First off, we're going to want to add a line to our visitors.py file to pause the script for 1 minute while our Pi connects to the WiFi. This is the crude way, but it's effective.

Run:
```
nano visitors.py
```
And add **sleep(60)** to line 35 (between **counter=0** and **# Initialize the Initial State Streamer**. Ctl-X, Y to save and exit.

Using the service **crontab** we can start our script at boot:

```
sudo crontab -e
```

Pick your favorite text editor (I like nano) and at the bottom of the file (under all of the comments), add **@reboot sudo python /home/pi/visitors.py**. If you named your script something else or put it in a different directory, replace /home/pi/visitors.py with the correct path. The path in my example is just the main Pi directory.

Save the file and reboot your Pi for it to take effect!

# Power to the Pi

If your pumpkin is going to be sitting too far from an outlet to be plugged in, portable batteries work great! I recommend [this one](https://www.amazon.com/Innogie-PPM900-6600mah-Smartphones-Tablets/dp/B00WU4NQT6/) - the pack lasted 12 hours!

**Make sure the Pi can still reach your houses WiFi!**

# Presentation is Everything

<p align="center">
<img width="50%" src="https://user-images.githubusercontent.com/10930201/31904540-2ecb2242-b7f1-11e7-8985-f4ef9f60a2fb.gif">
</p>

Carving a fake pumpkin to fit your project in is easy as...PUMPKIN PI.

<img width="100%" alt="trick or treat pumpkin" src="https://user-images.githubusercontent.com/10930201/31904827-eed34542-b7f1-11e7-8267-f2f1d12c4423.png">

I just cut a hole in the bottom big enough to fit my portable battery and a hole in the side that my motion sensor could peak out from!

Electrical tape is my best friend.

[<< Part 4: Your Personal Dashboard](Part-4.-Your-Personal-Dashboard)