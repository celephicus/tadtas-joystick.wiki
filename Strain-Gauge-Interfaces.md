## What is a strain gauge?

Simple answer: a sensor made of a resistance element so arranged that it is very sensitive to the tiny deflections induced in something when it is under mechanical strain. Complex answer: something so fiendishly sensitive to just about anything it will drive you mad trying to extract useful information from it.

A _strain gauge_ is a single element. They are usually used when combined in a Wheatstone bridge network and bonded to a mechanical member that takes the strain, so to speak. Then they are known as a _load cell_.

As usual, apply my general purpose engineering design problem solving algorithm. Refer in the first instance to ![Wikipedia](https://en.wikipedia.org/wiki/Strain_gauge). Then find some Sparkfun and Adafruit tutorials, here's one from Sparkfun to get you started: https://learn.sparkfun.com/tutorials/getting-started-with-load-cells/all 

## Interfacing
The electrical outputs from these things are tiny, a few mV or so! So naturally you need a specialised interface. These days you can get dedicated chips that combine the bias voltage for the load cell, differential amplifier and ADC in a single chip, pretty cheaply when you think what you are getting. 

The ADC will be extremely high resolution, often 24 bits or more, and are usually bipolar since the load cells can be put under negative strain easily enough. They are also very slow, maybe only 10 samples per second, as the ADC is probably of the delta-sigma type.

The interface to the controller is always serial, some variant of SPI or standard I2C bus. The ADC usually can be set to free run and either signal or can be polled to determine when a conversion is ready t be read.

## Examples

### HX711 
HX711 amplifiers are a 24 bit differential input ADC targeted specifically at strain gauges, and requiring very few external components for a complete interface solution. They have a somewhat bizarre serial interface with a clock input and a serial data output, but where the precise number of clock pulses determines the gain and which of 2 sets of inputs are converted. 

There are many different Arduino libraries for this part, I'm not sure why something so simple has so many to choose from. The library at https://github.com/bogde/HX711.git has what is required. Note that this appears newer than the standard Arduino library of the same name so I'm including it locally in the project. 

Library management for Arduino is not great, but it works for basic uses.

