Time to go over the code. 

# Creating a File
You can copy the script from [here](https://github.com/initialstate/trick-or-treat-tracker/blob/master/visitors.py) to your Pi a couple different ways.

My method of choice is to copy-paste while SSH'd into my Pi. First you create a new file:
```
nano visitors.py
```
Then you paste the copied script and save it with Ctl-x, y. You can edit it again at any time with the nano command.

# Script Overview
Before we try to run anything, we need to make a few edits and review what's happening in our script.

```python
import RPi.GPIO as GPIO
from time import sleep
from ISStreamer.Streamer import Streamer

# Tell the Pi we're going to use it's numbering system
GPIO.setmode(GPIO.BCM)
# Pins that D1 and LED are connected to
PIN=23
BLUE = 17
GREEN = 27
RED = 22

# Specify our motion sensor pin as input
GPIO.setup(PIN,GPIO.IN)
# Specify our LED pins as output
GPIO.setup(RED,GPIO.OUT)
GPIO.output(RED,0)
GPIO.setup(GREEN,GPIO.OUT)
GPIO.output(GREEN,0)
GPIO.setup(BLUE,GPIO.OUT)
GPIO.output(BLUE,0)
```
Lines 1-21 are for initialization. First we import the Pi's GPIO interface and a way to sleep our script. Then we import the Initial State streamer that we installed on the previous page.

**GPIO.setmode** specifies which numbering system we are using for the pins. Rather than physical location, we are using the Pi's numbering system. As in our diagram earlier, the pins we chose were 23, 17, 27, and 22. We then setup the motion pin as input and the LED pins as output.

```python

# Initial State bucket name (displayed)
BUCKET_NAME = ":jack_o_lantern: Trick or Treat Tracker" 
# Initial State bucket key (hidden)
BUCKET_KEY = "trickortreat"
# Initial State access key
ACCESS_KEY = "Your_Access_Key"

# Variables that ensure we don't stream that there was or wasn't motion twice in a row
# This saves on sent events and processing power
alreadyRecordedMotion = False
alreadyRecordedNoMotion = False
counter = 0

# Initialize the Initial State Streamer
streamer = Streamer(bucket_name=BUCKET_NAME, bucket_key=BUCKET_KEY, access_key=ACCESS_KEY)

# Turn on and set the LED to yellow
GPIO.output(RED,1)
GPIO.output(GREEN,1)
```
Lines 23-41 are important because we are initializing the Initial State streamer and setting the LED to yellow. **_Put your Initial State access key on line 28._**

```python
# Loop indefinitely
while True:
	# If the motion sensor pulls high (detects motion):
	if GPIO.input(PIN) == 1:
		print "Motion detected"
		# If we haven't streamed yet:
		if not alreadyRecordedMotion:
			counter = counter + 1
			# Set LED to red
			GPIO.output(RED,1)
			GPIO.output(GREEN,0)
			# Stream to Initial State
			streamer.log(":ghost: or :chocolate_bar:?",":chocolate_bar: Time For Treats!")
			streamer.log(":candy: Hungry Humans? :candy:",counter)
			streamer.flush()
			alreadyRecordedMotion = True
			alreadyRecordedNoMotion = False
		else:
			# Pause the script for 1 second
			sleep(1)
	else:
		print "No motion detected"
		# If we haven't streamed yet:
		if not alreadyRecordedNoMotion:
			# Set LED to yellow
			GPIO.output(RED,1)
			GPIO.output(GREEN,1)
			# Stream to Initial State
			streamer.log(":ghost: or :chocolate_bar:?",":no_pedestrians: No One Around")
			streamer.flush()
			alreadyRecordedNoMotion = True
			alreadyRecordedMotion = False
		else:
			# Pause the script for 1 second
			sleep(1)
```
Lines 43-77 are the meat of the code. If motion is detected the script will check to see if ":chocolate_bar: Time For Treats!" has already been streamed. If it hasn't, it's sent to Initial State and the LED is set to red; if it has, the script waits 1 second and then reads from the motion sensor again.

The same goes for if no motion is detected.

# Running the Script
It's time to test the code out! Make sure you've saved your edited file with your access key added on line 28, and then enter into the terminal:
```
python visitors.py
```

You should see the LED come on and "No motion detected" start printing out to the command line. Try waving your hand over the motion sensor - you should now see a red light and "Motion detected" start printing!

Now to verify that our readings are being streamed to Initial State.

[<< Part 4: Initial State](Part-4.-Initial-State) - [Part 4: Your Personal Dashboard >>](Part-4.-Your-Personal-Dashboard)