![](https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Media/DRV2605L.jpg)

I decided to use this particular haptic driver because it offered a lot of cool features that are easy to work with, once
you know what is going on with the code. There is also some documentation that was offered through the vendor that was slightly helpful. The examples that are given really don't provide enough detail as to what is going on and how to work with it. They are really only applicable to their proposed project. Figuring out how to correctly set up the driver for a specific use had became a struggle because there wasn't any detailed explanations of how it works. Therefore, I hope to debunk this through this wiki.

First, you will need to solder some pins to the chip. You will need solder wick and a solder gun for this. Simply heat both the chip and the pin for a short period of time and then place the solder wick on it. Pull away after making contact with the wick. It will fall naturally into place if you don't try to push it around. So pull away after the wick melts.
I found a simple video to help with this task.

Link: https://www.youtube.com/watch?v=VF_srak6imo

Second, you will need to download the DRV2605L library for your micro-controller. I've written some simple notes on breakdown of the functions on the code page if you aren't going to be using an Arduino.

Link: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Code-Base/Sparkfun-Haptic-Driver-Functions

If you are planning on on usong an Arduino, then it is very simple to get the library.

1) Sketch -> Include Library -> Manage Libraries

2) In the search box, search for the DRV2605L and install the library shown below that says installed.
![](https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Media/Library%20search.PNG)

Third, you will need to figure out what type of motor you will be using. This driver is compatable with both LRAs and ERMs. I decided to go with an LRA because of their compact size. You have to specify in your code what type of motor you are using because they operate differently. 

After that, it simply comes down to wiring it up and coding

This haptic driver offers 8 different modes that it can run on:

1) 0x00: get out of standby and use internal trigger (using GO command)

     -This is simply using the functions that are provided by Arduino library. You can access different waveforms and
      initiate them in different orders. I'll demonstrate methods to alter the predefined waveforms later on. 

2) 0x01: get out of standby + use External Trigger (edge triggered)

     -This can be used to make your own waveforms, or you can still use theirs. The difference between this and the
      previous mode, is that you control when the motor drives more precisely. This is how you can create specific 
      vibration patterns of your own. You are able to use their waveforms in this mode as well. Please note that the
      enable pin needs to be connected to the VCC and the trigger pin needs to be connected to your Arduino's output
      pin.

3) 0x02: get out of standby + External Trigger (level triggered)

      -This is similar to the previous mode, except this is level trigger, which means that it is trigger when the bit is
       high and not simply when it rises or falls.

4) 0x03: get out of standby + PWM input and analog output

      -This is the mode that is used to drive the haptic motor with PWM. PWM stands for pulse width modulation and it is a
       great way to create strong waveforms. You basically have an analog intensity pin as the enable and a digital pin 
       for the trigger. Varying combinations of delays and different analog values can allow you to create your own
       waveforms. These tend to be much stronger than the 0x01 and 0x02 modes. The lower the value you write to the PWM 
       output, the harder it will vibrate. To make it stop, simply write a value of 255.

5) 0x04: use Audio to Vibe

      -This mode takes in audio data and converts it to meaningful haptics. There are simple functions that are provided
       in the Arduino library that basically do all of the necessary conversions conversions. I would recommend using a 
       different micro-controller than the Arduino Uno if you plan on using this mode. 

6) 0x05: use real time playback
    
     -This can be used to provide real time feedback. A good example of this is if you wanted to create vibrations that 
      are very precise at braking and over driving off a button push.

7) 0x06: perform a diagnostic - result stored in diagnostic bit in register 0x00

      -This determines if the motor that you are using is compatible with the driver or not. 
       This diagnostic is preformed with the data received from the back EMF smart loop architecture.

8) 0x07: run auto calibration.

      -This figures out the value that you should use for the motor select.

**Please note that when you switch between modes, you will need to unplug your power supply to the driver. You could also run the auto calibration mode, but it's faster to disconnect the power. This is needed because the mass in the motor may get stuck in a certain position with the new current if it doesn't return to it's resting state. This may only be a problem with LRA, since I haven't worked with ERM.**

I would suggest that you look at the data sheet, that was provided by Texas Instrument, to understand what each of these functions do in more detail, if you are interested in it's capabilities.

Link: https://github.com/tanman8888/Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm/blob/master/Documentation/drv2605l.pdf
