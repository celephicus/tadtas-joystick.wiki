## What is a strain gauge?

Simple answer: a sensor made of a resistance element so arranged that it is very sensitive to the tiny deflections induced by mechanical strain. Complex answer: something so fiendishly sensitive to just about anything it will drive you mad trying to extract useful information from it.

A _strain gauge_ is a single element. They are usually used when combined in a Wheatstone bridge network and bonded to a mechanical member that takes the strain, so to speak. Then they are known as a _load cell_.

To learn more, I applied my general purpose engineering design problem solving algorithm. Refer in the first instance to [Wikipedia](https://en.wikipedia.org/wiki/Strain_gauge). Then find some Sparkfun and Adafruit tutorials, here's one from [Sparkfun](https://learn.sparkfun.com/tutorials/getting-started-with-load-cells/all) to get you started.

## Interfacing
The electrical outputs from these things are tiny, a few mV or so! So naturally you need a specialised interface. These days you can get dedicated chips that combine the bias voltage for the load cell, differential amplifier and ADC in a single chip, pretty cheaply when you think what you are getting. 

The ADC will be extremely high resolution, often 24 bits or more, and are usually bipolar since the load cells can be put under negative strain easily enough. They are also very slow, maybe only 10 samples per second, as the ADC is probably of the delta-sigma type.

The interface to the controller is always serial, some variant of SPI or standard I2C bus. The ADC usually can be set to free run and either signal or can be polled to determine when a conversion is ready t be read.

## Examples

### HX711 
HX711 amplifiers are a 24 bit differential input ADC targeted specifically at strain gauges, and requiring very few external components for a complete interface solution. They have a somewhat bizarre serial interface with a clock input and a serial data output, but where the precise number of clock pulses determines the gain and which of 2 sets of inputs are converted. 

There are breakout boards readily obtainable for these parts, copied from the [Sparkfun design](https://www.sparkfun.com/products/13879). 

There are many different Arduino libraries for this part, I'm not sure why something so simple has so many to choose from.
The [Arduino standard library](https://www.arduino.cc/reference/en/libraries/hx711-arduino-library/) from github user [bogde](https://github.com/bogde/HX711) is at version 0.7.4, and appears to be under active development, judging by the issue list. 
Jon Oxer uses  [HX711_ADC by Olav Kallhovd](https://github.com/olkal/HX711_ADC.git) which has some elementary non-linear filtering to remove outlying values.

There is also a library by [compugician](https://github.com/compugician/HX711-multi.git) forked from Bogde's that uses a common clock for all the amplifiers, which saves pins and also guarantees maximum throughput. It is very basic and does not offer scaling, but it does have a simple tare function. 

This library looks like a go, it can sample all 3 channels simultaneously at about 92ms, and seems very reliable. I have changed the data pins to have an input pullup, since this means that they default to not ready if the module becomes disconnected. There should also be a timeout to catch if the module does not become ready within a few hundred ms. 
The noise plots show no impulsive noise, glitches of a single value massively different to the average, I don't know why many libraries attempt to remove such with non-linear filters. 

### NAU7802
These are similiar to the HX711 but are dual channel, so ideal for xy applications. Jon Oxer uses them in a version of his [Zerostick](https://github.com/SuperHouse/ZEROSTICK.git).
 