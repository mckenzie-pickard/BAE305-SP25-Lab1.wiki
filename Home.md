Welcome to the BAE305-SP25-Lab1 wiki!
# Laboratory Report for Lab 1 of BAE305 Spring 2025
# Lab 1: Knowing your Instruments
* By: McKenzie Pickard and Philip Caldbeck
* 3 February 2025
# Summary
In this lab, we were able to learn about how to use different types of electronic test equipment's that we will be using throughout the semester. This lab was also used to help introduce us to GitHub and how to use it for future collaborations and reports. We were able to use these equipment to measure the resistance in various resistors, capacitance in different capacitors, and the voltage output of the DCPS. We were able to measure the resistor values through color matching it using the resistor charts and by the Fluke DMM. The capacitance was measured through the Fluke DMM as well. By using the DC Power Supply, the voltage values were recorded and compared depending on the different outputs: 1.5V, 7V, 12V. The oscilloscope was used to measure the amplitude and frequency of the waves. 

After completing the lab, we were able to see that the measured capacitors were within range of the stated value. Looking at the different outputs using the D.C. Power Supply, we saw that the values remained close to its intended values. For example, the 7V, by using the 1-20V output remained within a thousandth of 7V, sitting at 6.98V. The 12V output for 7V stayed at around 12.01V while the 3.3/5V output was 5.178V. While we were using the Function Generator to compare different methods of gathering data for the amplitude and frequency, we gathered that the Fluke DMM was the least reliable compared to the moveable cursors, measurement button, and counting squares method. 
## Materials
* 4 different resistors
* 4 different capacitors
* 10kΩ Resistor
# Assembly Procedure
[Equipment Used](https://github.com/mckenzie-pickard/BAE305-SP25-Lab1/blob/main/processed-DAB53B7B-C116-4807-B3AC-066FF8BC4371.jpeg)
1. Make a table for the 4 resistors that include columns labelled, Color Code, Expected Resistance, Maximum Value, Minimum Value, and Measured Resistance. 
2. Fill out the table using the Fluke DMM and then make separate calculations to find the maximum and minimum values based off of the tolerances. 
3. If the measured values aren't within the maximum and minimum values, then it isn't within tolerance for the resistor.
4. Using a similar method to step 2, using the Fluke DMM to measure the capacitance for the 4 capacitors and decide if it aligns with the expected value.
5. Turn on the D.C. Power Supply and set the main output current to the minimum value (this goes for all the other knobs as well). Then set the voltage to one of the three voltage values: +1.5V, +7.0V, +12.0V. Make sure to change the leads to the DMM to see if they are set to measure voltage and then set the front dial to read D.C. voltage. 
[Example of +7.0V on D.C. Power Supply with Fluke DMM](https://github.com/mckenzie-pickard/BAE305-SP25-Lab1/blob/main/processed-677FD8E2-3E43-4906-A9B6-B7FB1DBC2488.jpeg)
6. Make a 4x4 table and label them based off of the voltages (1.5, 7, 12 V) and the other for the leads (1-20V, 12V, 3.3/5V). By changing the lead outputs for each of the different voltages, measure the voltage values using the DMM. 
7. Grab the 10kΩ resistor and connect it to the output of the Function Generator and set it to produce a 2kHz sine wave of maximum amplitude.
8. Use the oscilloscope to observe the signal to measure for amplitude and frequency. Measure them by using 4 methods: counting the squares, moving the cursors, measurement button, and using the Fluke DMM.
[Oscilloscope sine wave ](https://github.com/mckenzie-pickard/BAE305-SP25-Lab1/blob/main/processed-CD8F19FB-4DDA-4C3A-ABDA-7BE89D35EBAA.jpeg)
9. Mess around with the frequency and amplitude features of the generated sinusoidal and record what happens in the oscilloscope and the DMM.
## Test Equipment
* Digital Multimeter
* Function Generator
* Oscilloscope
* Computer
* D.C. Power Supply
## Test Procedures
* To measure the resistance for each resistor, attach each lead from the Fluke DMM, which is set to the Ω settings, to each end of the resistor.
* To calculate for the maximum and minimum value, use the expected resistance value (from the colors on the resistor) and either add it or minus it from the expected resistance value multiplied by the tolerance value (example: 20% would be 0.2). Add it for maximum and minus for minimum.
* To measure the capacitance, set the Fluke DMM to measure for farad (it looks like a pair of parallel lines) and then attach the leads to each end of the capacitance.
* When measuring for the different voltages and outputs, you need to change the bottom lead for the D.C. Power Supply to the correct output (3.3/5V, 12VDC, 1-20V). Make sure to move the other lead, so it's directly above it.
# Results
| Color for Resistors | Expected Resistance Value (Ω) | Measured Resistance Value (Ω) | Max.(Ω) | Min.(Ω) |
| ------ | :-----------------------------: | :---------------------------: | :----: | :----: |
| Brown, Green, Black, Gold | 15 (+-) 5% | 15 | 18 | 12 |
| Brown Black Brown Gold | 100 (+-) 5% | 99 | 120 | 80 |
| Green Blue Red Gold | 5.6k (+-) 5% | 5.61k | 6.72k | 4.48k |
| Brown Black Blue Gold | 10M (+-) 5% | 10.16M | 12M | 8M |

| Capacitors | Expected Value (F) | Measured Value (F) |
| ---------- | :------------------: | :------------------: |
| 1 | 100 uF (+-) 20% | 104.1 uF |
| 2: 105Z | 1 uF +80% -20% | 1.17 uF |
| 3: 22J | 22 pF | 0.3 nF |
| 4: 102K | 1 nF +-10% | 1.3 nF |

Our multimeter cannot measure below 300nF, so we would need to use an RCL circuit to measure this capacitor (4).

| Lead Outputs | 1.5V | 7V | 12V | 
| ------------ | :----: | :--: | :---: |
| 1-20 V | 1.495 V | 6.98 V | 12.01 V |
| 12 V | 12.01 V | 12.01 V | 12.01 V |
| 3.3/5 V | 5.176 V | 5.177 V | 5.178 V |

The 1.5, 7 and 12 V are the voltage inputs into the D.C Power Supply. 

| Methods for FG | Amplitude (V) | Frequency (kHz) | 
| -------------- | :-------------: | :---------------: | 
| Counting Squares | 10 | 2 | 
| Moveable Cursors | 10.4 | 2.016 | 
| Measurement Button | 10.6 | 2.015 | 
| Fluke DMM | 7.10 | 2.013 | 

The Different methods are for the Function Generator and the sine waves produced. 
# Discussion
## Objective 1: Use the above-listed lab equipment to measure and verify equipment, component, and circuit values.
### Discussion Question 1
When looking at the  D.C. voltage and DMM, the instruments do agree with each other as the values remained within a few thousandths of a volt. This shows that out Fluke DMM is accurate and that the D.C. Power Supply can supply the prescribed voltage to within a few thousandths of a volt of accuracy.
### Discussion Question 2
After using the 4 methods on the Function Generator, the instruments do not agree with each other. The Fluke DMM multimeter differs. The amplitude of the voltage as measured by the multimeter of sine wave functions uses the Root Mean Square approach. Essentially, it divides the amplitude by the square root of 2. This yields approximately 10V/1.414, or about 7.1V. This is why the Fluke DMM is displaying a different value for the amplitude (7.1V) when compared to the values we estimated using the three other methods (counting squares, moveable cursors, measurement button), which yielded an amplitude in the 10.4-10.6V range as shown in the table above. 
# Conclusion
After completion of this lab, we were able to gain crucial skills that will be used constantly throughout the remainder of the semester. On the practical side, we were able to practice using the Fluke DMM as a quick way to measure resistance, voltage, and capacitance in a variety of circuit configuration. Additionally, we used the oscilloscope, which is another great tool in analyzing circuits, especially when it comes to troubleshooting issues within complex circuits. We also spent some time identifying and measuring the expected and true values of both resistors and capacitors. This brought to light the importance of verifying the accuracy of our electrical components and knowing that we cannot always take the printed resistance / capacitance at face-value. All these tools will be very useful as we begin the process of designing, building, and optimizing our project over the semester. 

Additionally, this lab provided important insight into the uses and limitations of the equipment available for us to use. We learned about the differences in measurement accuracy and procedure between the Fluke DMM and the oscilloscope. We also gain valuable knowledge on how changing the frequency and amplitude affects the generated signal, and why recognizing these patterns could help us in diagnosing issues within circuits. 