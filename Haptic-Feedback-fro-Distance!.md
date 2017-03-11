**Welcome to the Haptic-Feedback-for-Distance-Recognition-ECE-387-Midterm wiki!**

The objective of this project was to provide some type of feedback for distance recognition. I needed a sensation that wouldn't distract the user from operating the machine.The perfect solution for this is haptic feedback. This project consists of an ultrasonic sensor integrated with a haptic driver. The wiring is very simple and I've tried to make the code easy to understand so that you can use it for your projects!

There are many different ways to incorporate haptics in a project, but I ended up using the SparkFun DRV2605L Haptic Motor Driver. There are several other options to drive a vibration motor, but this chip makes things much easier. The chip has 134 built in waveforms that you can access and it also has a smart loop architecture that helps detect and fix problems with the motor. The chip is compatible with both erm and lra motors. The haptic driver also has 8 different modes that it can run on: 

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

       -This

4) 0x03: get out of standby + PWM input and analog output

      -This is the mode that is used to drive the haptic motor with PWM. PWM stands for pulse width modulation and it is a
       great way to create strong waveforms. You basically have an analog intensity pin as the enable and a digital pin 
       for the trigger. Varying combinations of delays and different analog values can allow you to create your own
       waveforms. These tend to be much stronger than the 0x01 and 0x02 modes.

5) 0x04: use Audio to Vibe

      -This mode takes in audio data and converts it to meaningful haptics. There are simple functions that are provided
       in the arduino library that basically does all of the conversions.

6) 0x05: use real time playback
    
      -This

7) 0x06: perform a diagnostic - result stored in diagnostic bit in register 0x00

       -This determines if the motor that you are using is compatible with the driver or not. This diagnostic is preformed
        with the data received from the back EMF smart loop architecture.

8) 0x07: run auto calibration.

       -This calibrates the motor to ensure the best state for it to start.

**Please note that when you switch between modes, you will need to unplug your power supply to the driver. You could also run the auto calibration mode, but it's faster to disconnect the power. This is needed because the mass in the motor may get stuck in a certain position with the new current if it doesn't return to it's resting state. This may only be a problem with LRA, since I haven't worked with ERM.**

**Please also note that even though the driver and motor are rated for slightly more than 5V, the driver doesn't operate correctly with 5V.**

I chose to use a linear resonant actuator (lra) because of how compact they are. They are essentially just a mass on a spring and as a current is flowing through the spring, the mass will move up and down, which creates a vibrating sensation. I have marked in the code what you'll need to change if you decide to use an erm. I worked with acouple modes to demonstrate the different features that the driver has to offer. There is also a breakdown of each function that is available for the driver for arduino in the example code file. It's nice to see what each function is actually doing.

Working with the HC-SR04 ultrasonic sensor was very straight forward with the included arduino library. I break it down more in depth later on. The example code provided in the arduino IDE provided the exact data that I was needing. There are weird things that happen if there are objects too close to the sensor. The data points lower than 3 cm tend to jump to very negative values or to random value altogether. It also has trouble detecting objects that aren't flat. In order to get around this, I found a combination of the bode rate and the braking time that seems to avoid problems of false detection.The analog data is converted to digital and then used to indicate if there should be feedback or not.I will explain this in more detail later on. It also determines the type of feedback that is provided.

Possible applications:

1) I intend on incorporating this system into a larger project that I'm working on. I want to add this to an RC car to provide feedback if it gets too close to something.

2) Long term, I'd like to see this incorporated into cars. I'd like the vibration motor to provide feedback that isn't as distracting as noise, that will also be significant enough to get the user's attention. The motor will be placed in the steering wheel and the ultrasonic sensor will be set up like how the current detecting systems are.