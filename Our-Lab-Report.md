#  Lab 1 — Knowing Your Instruments

***
Names of people involved (group members): Zachary Lloyd,  Andrew Meade, Z Uruakpa
Date work was submitted: 2/3/25
***
## Summary: 
The intent of the lab is to familiarize ourselves with electronic test equipment we'll be using in future lab assignments. In objective 1: we'll use the lab equipment described in the method section to measure and verify equipment, component, and circuit values.

Once completed, it became apparent that the DMM was the most reliable instrument for measuring the output of equipment, more so than the readouts on the equipment themselves.
***
## Methods/Tests: 

### Test Equipment:
1. Fluke 87 V DMM
2. Oscilloscope Tektronix TS2012
3. Function Generator
4. DC Power Supply
5. Digital Multimeter
6. A computer
7. Four resistors of different values
8. Four capacitors of different values

## Procedure:
The above-listed lab equipment was used to measure and verify equipment, component, and circuit values of four resistors and capacitors of different values, and was used to measure the voltage output of DC power supply as well as the function generator output.

First, each resistor and capacitor were measured against their expected manufacturing value using a Fuke DMM. The actual value was compared within allowable values and tolerances to check for accuracy. This was done twice for good measure and all sources of error were accounted for and removed.

The DC Power supply was powered on and its main output current was to minimum while its voltage values were set to +1.5V, then +7.0V, and then +12.0V, as well as the 3.3/5.0V and the 12V outputs. Leads to the DMM were double-checked to ensure they were set to measure voltage and the front dial was set to read D.C. voltage. Each of the set voltages was then measured with the DMM using the provided cables. DMM readings were then compared with the meter on the front of the power supply and the expected values for the auxiliary outputs and results were documented appropriately

Finally, a 10KΩ resistor was connected to the output of the Function Generator and the Function Generator was set to produce a 2kHz sine wave of maximum amplitude, while its signal was observed using an oscilloscope.  
The amplitude and frequency of the wave were then measured using 4 different methods: “Counting squares” on the oscilloscope screen, Using the moveable cursors on the oscilloscope, Using the measurement features of the oscilloscope, and using a Fluke DMM, and their values were compared to the dial settings on the Function Generator. Values were then collated in a table.


##### Pictures below show the process:

![image](https://github.com/user-attachments/assets/62809bdc-f55b-4ec1-854d-1dc3a74ca9a1)
*Image 1.* The initial breadboard setup, including the resistors and capacitors we'd be testing.

![image](https://github.com/user-attachments/assets/ddf62b9d-347a-4f39-a80c-55db1e147a94)
*Image 2.* Andrew testing a resistor using a DMM. Here, he attaches the alligator clips to either end of the resistor, placing the DMM in parallel.*

![image](https://github.com/user-attachments/assets/7b96368e-83c5-48d8-9ac0-79ee83ca7500)
*Image 3.* Having hooked up the Oscilloscope, we can begin to set up the circuit as described in the lab report.

![image](https://github.com/user-attachments/assets/ad0f1a96-1dd5-496b-be2f-ed3fe4785e74)
*Image 4.* Dr. Jarro adjusts the new function generator as he verifies that there is something well and truly funky with the numbers we were getting.

***
## Results: 
Data or outcome from the work. Should include:

**OBJECTIVE 1**
**The Resistance**
|Expected R (&Omega;)|Measured R (&Omega;)|Tolerable?
|-|-|-|
|10|10.1|Yes|
|150|148.5|Yes|
|5.2k|4.99k|Yes|
|2.2M|2.215M|Yes|


**Capacitance, sir**
|Expected C (&mu;F)|Measured C (&mu;F)|Tolerable?|
|-|-|-|
|10|8.86|Yes|
|1|1.11|Yes|
|1e^-3|1.33e^-3|Yes*|
|2e^-5|3.5e^-4|Yes*|
__Note:__ Polarity doesn't affect capacitance


**Amazon Delivery Rating**
*aka: the difference between what the power supply says it delivers, and what really gets there*
|DMM (V)|Supply (V)|
|-|-|
|4.68|5.00|
|1.49|1.50|
|6.99|7.00|
|11.99|12.00|
|3.392|3.300/5.000|


**Frequency Generator (FQ) vs. Measurement**
|Metric|Measured Value (kHz)|
|-|-|
|FQ|2|
|Counting Squares|2|
|Cursors|2|
|DMM|1.575|

Drawings
Pictures
***
## Discussion: 
We were able to get a good grasp of what all of our equipment measured in this lab. Except for a couple of instances we'll discuss, we got the different devices to agree with each other and were able to find all of our values effectively. While there was variation between expected and measured values, it was within tolerance for all components, and we only ran into two exceptions.
*Discussion Question 1*When measuring the capacitance of the capacitors provided, the DMM consistently recorded 3.3e^-4 when attached to the circuit, likely due to the plates in the bread board having a parasitic capacitance. This was taken as a margin of error for this device and this is why the data is considered to be within tolerance in the results for Objective 1.2. 
*Discussion Question 2* 
When measuring the wave created by the function generator using the oscilloscope and Fluke DMM, we were able to verify the wave on the oscilloscope using cursors and counting squares. However, on the fluke DMM, the value was measured at 1.575 kHz vs. the 2 kHz supposedly delivered in the system, which remains unexplained, even after Dr. Jarro's in-depth investigation. We think there was some measurement error between the function generator and the DMM. 

***
## Conclusion: 
While most components can be accepted as their labelled values, there is always variation in manufacturing and wear and tear that makes it important to doublecheck expected values. While all the ones we checked were within their tolerances, there was always a difference compared to the expected values that might be important in very precise setups. Different measurement devices also have their own accompanying error, so if a value is incredibly crucial it should be verified multiple ways before being recorded as a result. We ran into issues with our DMM measuring capacitance when there was no capacitor attached, and that's a good example of the kind of error that might be a hang-up if you didn't know it was happening and were looking for the capacitance we were, in the micro or pico-farads range. We also had a larger unexplained error in the last section, measuring the wave produced by our function generator with the DMM. Despite trying multiple power supplies, oscilloscopes, and DMMs, we were unable to get the value of frequency to read as it was supposed to. While we were ultimately unable to solve that issue, we were at least able to find our expected values with other equipment and gain an understanding of the kinds of issues that can come up with verifying these values in a circuit. 
 
