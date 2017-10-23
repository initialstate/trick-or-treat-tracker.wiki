![trick or treat tracker real](https://user-images.githubusercontent.com/10930201/31898727-5f7f4204-b7df-11e7-8b32-69ee799da41f.JPG)
> Note: Please do not judge my crazy-looking wiring - I didn't want this setup to be permanent. Every type of tie line + electrical tape for the win.

# Connect the LED

Now that we've got the motion sensor hooked up, it's time to add an LED! _Make sure that your Pi is still powered down._ I used an RGB LED from a Canakit (very similar to [this one](https://www.sparkfun.com/products/9264)), which is basically a Red, Blue, and Green LED all in one.

LEDs are a bit more tricky than the motion sensor because they require a resistor in order to run correctly without damaging them or the Pi. I used three 220 ohm resistors because those came with the kit my LED came from ([this kit](https://www.canakit.com/raspberry-pi-gpio-breakout-bundle.html)). 220 and 330 ohm resistors are usually used with LEDs.

To wire everything up you can either:
1. Solder the LED legs to the resistors and then run the wires into the Pi
2. Use a breadboard and tie lines to connect everything
3. Use tie lines and electrical tape to connect everything (like I did)

If you choose to use tie lines, you'll need 4 [female-to-male](https://www.adafruit.com/product/1953) and 3 [female-to-female](https://www.adafruit.com/product/1951) tie lines.

> Note: For my setup I used 2 female-to-male tie lines on the GND connection so that the wire length matched the others. You can also just used 1 female-to-male tie line that is 6" instead of 3".

![pi zero w motion pinout](https://cloud.githubusercontent.com/assets/10930201/24475458/85b2e9fa-1495-11e7-8277-81362e49fde6.JPG)

Here is the reference pinout that I showed you in the previous step. We will be connecting our LED to GPIOs 17, 27, and 22. This is a little bit trickier than the motion sensor, though, because the legs on the LED correspond to a specific color! The long leg is GND; and, on my LED at least, the legs went Red, GND, Blue, Green. I connected Red to GPIO 22, Blue to 17, and Green to 27:

![trick or treat tracker led circuit](https://user-images.githubusercontent.com/10930201/31897465-180609ce-b7dc-11e7-84e0-2f0fe9877eed.png)

Your final circuit should look like this:

![trick or treat tracker circuit](https://user-images.githubusercontent.com/10930201/31906087-c814c350-b7f5-11e7-94ea-4185a079b47a.png)

On to setting up our dashboard and getting started! 

[<< Part 2: Connecting the Motion Sensor](Part-2.-Connecting-the-Motion-Sensor) - [Part 4: Creating Your Dashboard >>](Part-4.-Creating-Your-Dashboard)