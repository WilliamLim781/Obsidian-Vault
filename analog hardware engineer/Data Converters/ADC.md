## what is it?
An ADC (analog to digital converter) also known as a A/D converter is a circuit that converts and analog signal to a digital signal. 

## how does it work?
An ADC takes in a reference voltage and a reference ground. These two points will serve are the max and min voltage that can be converted into a digital signal. The analog signal is mapped between 0 and 2<sup>n</sup> where N is the number of bits that comprise the ADC. How the ADC measures the analog signal is dependent on the topology of the circuit . An easy one is the flash converter where a voltage ladder is used to break down the reference voltage into different steps. As you go down the voltage ladder the output gets smaller and smaller. Then you compare each output of the resistor to the input signal. In this particular example when the input voltage is greater than the reference voltage then that particular output becomes one. As the signal rises more and more of the output get set to one and as the signal goes down less and less of the output get set to one. These outputs then get converted to a binary output using an encoder.

![[Pasted image 20261216185816.png]]

## Sampling rate
Sampling rate is how many times per second a signal is gets turned into a discrete sample measured in S/S or samples per second. It can also be referred to as sample rate and sampling frequency. generally you will want this to be high enough where the [[Nyquist Frequency]] is above the targeted frequencies needed.