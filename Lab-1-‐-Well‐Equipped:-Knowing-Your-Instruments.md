# Lab 1 - Well-Equipped

# By: Noah Lane, Lilly Schlaug 
# Summary
The main goal of this lab is to measure and verify the resistance of various resistors, capacitance of various capacitors, the voltage output of the DC power supply and the function generator signal. To begin, the capacitors and resistors labeled values were documented and then the actual values were determined using a digital multimeter(DMM) to determine if the values were within tolerance limits. Next, all three outputs of the D.C. power supply were tested by clipping the DMM to the output leads. The main output was then tested at 1.5V, 7V, and 12V followed by the second output at both 3.3V and 5V modes and then the last output at 12V. The function generator was the last implement to be tested using four different methods: counting the squares on the oscilloscope screen, using the cursors to find the peak amplitude and frequency, the measurement feature, and then using  the DMM. After concluding the lab we found that the resistors exceeded tolerance limits above 3.3 megaohms while all capacitors maintained specified tolerances. The DC power supply had the greatest errors at lower voltage settings which could be an indication of the state of the DMM and the power supply itself. After testing all four methods for the frequency generator, the voltage amplitude was off on all methods by 2V even though the function generator output was set to 10V. The frequency values also differed by 8.95% to 12.5% error indicating that the equipment could use some repairs.

# Materials
22 ohm, 2 kiloohm, 10 kiloohm, and 3.3 megaohm resistors

0.001 microfarad, 0.01 microfarad, 10 microfarad and 100 microfarad capacitors

# Assembly Procedures

Resistor/capacitor assembly
1. Record the existing resistance/capacitance running through the cables without any components connected
2. hook positive and negative clips of the DMM to the resistor/capacitor

D.C. power supply assembly
1. Plug in the unit with the leads connected to the main output and that the leads are not live
2. Set the main current output to minimum
3. Connect the DMM to the leads and check for any existing voltage

Function generator assembly
1. Turn on function generator and oscilloscope 
2. Connect a 10 kiloohm resistor to the outputs of the function generator
3. Connect the lead of the oscilloscope to the positive terminal of the function generator
4. Adjust the settings of the function generator to 2 kilohertz frequency and 10V amplitude 

# Test Equipment
DMM, D.C. power supply, AC function generator, oscilloscope 
# Test Procedures

Resistance/Capacitance Testing
1. Record existing resistance/capacitance measurement from the digital multimeter without any component connected
1. Record resistance/capacitance reading from the digital multimeter
2. Subtract the existing condition from the collected measurement and record the data
3. Repeat steps 1 and 2 for all four resistors and capacitors 

DC Power Supply Testing
1. Begin with leads in the main output
2. Record the voltage listed on the screen of the DC power supply
3. Activate the current and record the active voltage measurement 
4. Turn off the current and adjust the voltage 
5.Repeat steps 3 and 4 for 7V, and 12V main output settings
6. Turn off the current and change the leads to the 3.3/5V output
7. Record the expected voltage and the active voltage measurement
8. Repeat step 7 for the 5.5V setting
9. Change the leads to the 12V output 
10. Record the expected output and active output

Function Generator Testing
1. Record expected output values for the function generator of 10V for amplitude and 2kilohertz for frequency

Counting Squares

2. Count the number of squares from the crest to trough
3. Multiply the value by 2 to get the wave amplitude in volts and record
4. Count the number of squares from peak to peak for wave frequency in kilohertz and record 

Moveable Cursors

5. Using the vertical cursor on the oscilloscope find the peak amplitude in volts and record the displayed value
6. Using the horizontal cursor find the wave frequency and record the displayed value

Measurement Feature

7.Using the measure button record the displayed values for amplitude and frequency

Fluke DMM

8. Attach the leads of the digital multimeter to the positive and negative terminals of the function generator
9. Using the voltage setting record the voltage of the function generator
10. Multiply the recorded voltage by 2 and then multiply the value by sqrt(2) to find the amplitude voltage
11. Using the frequency setting on the digital multimeter record the frequency in kilohertz

# Test Results

| Resistor | Tolerance | Actual Resistance | Percent Error |
|----------|-----------|-------------------|---------------|
|22|5%|21.7|-1.36|
|2000|5%|1962.4|-1.88|
|10000|5%|9.96*10^3|-0.41|
|3.3*10^6|5%|3.50*10^6|-6.06|

The 22ohm,2kiloohm,and 10kiloohm resistor values were within their specified tolerance ranges. The 3.3 megaohm resistor fell outside of the +/- 5% tolerance range with a value of 3.49 megaohms, -6.6% difference from the labeled value.

| Capacitor | Tolerance | Actual Capacitance | Percent Error |
|-----------|-----------|--------------------|---------------|
|0.001|10%|0.00103|3|
|0.01|10%|0.0105|5|
|10|N/A|10.24|2.40|
|100|N/A|98.1|-1.91|

The capacitors yielded smaller differences when compared to the resistors with tolerance values ranging from 1.9% to 5% difference from their labeled values. the 0.01 and 0.001 microfarad capacitors had tolerance ranges listed of +/- 10% and both fell in this range with 0.0105microfarads(5%) and 0.00103microfarads(3%) respectively.

| Output | Voltage | Actual Voltage | Percent Error |
|--------|---------|----------------|---------------|
|1|1.5|1.48|-1.33|
|1|7.0|6.99|-0.14
|1|12|11.99|-0.08|
|2|3.3|3.41|3.33|
|2|5|5.19|3.78|
|3|12|12.01|0.08|

The DC power supplies main output generated negative percent differences for the 1.5V,7V and 12V settings,1.48V(-1.33%), -6.99V(-0.14%), and 11.99V(-0.08%), increasing in accuracy directly with the increase in voltage levels. The 3.3/5V output generated higher voltages than listed with 3.41V(3.33%) and 5.189V(3.78%) respectively. The 12V output generated 12.01V(0.08%) which was off by 0.02V from the main output value for 12V.

| Method | Actual Amplitude | Percent Error Amplitude| Actual Frequency | Percent Error Frequency|
|--------|------------------|------------------------|------------------|------------------------|
|1|12.2|22|2.25|12.5|
|2|12.3|23|2.19|9.65|
|3|12.2|22|2.18|9.1|
|4|11.68|16.81|2.18|8.95|

The four methods used to measure the function generator output all resulted in different values. The amplitude voltage for each method measured out to roughly 12V which is off by 2V from the output setting on the function generator. The resulting frequency values also varied for each method resulting in values from 2.17 to 2.25 kilohertz. The method that resulted in readings closest to the set values on the function generator was using the digital multimeter that measured a 11.68V(16.81%) amplitude and 2.17(8.95%) kilohertz frequency.

# Discussion

Discussion Question 1: Do the instruments agree with each other? Why? 

For the DC power supply the measurements do not agree with each other. This could be a result of the the main outlet not having a fixed setting and experiencing connection losses in the system resulting in a decreased power output. It is also possible that the DMM through its continued use now has difficulty producing accurate measurements at lower voltages.

Discussion Question 2: Do the instruments agree? Why? 

For the function generator, not only did the amplitude and frequency measurements vary between each testing method but they also differed from the settings of the generator itself. The output voltage of the function generator was set to 10V but registered approximately 12V for all four methods. This could be the result of the function generator being in poor condition. The frequencies measured were all above the 2 kilohertz that the generator was set to as well but with lower percent differences overall with the most accurate readings resulting from the measurement tool and the DMM reading. The larger differences between the counting squares method and using cursors could be due to operator error.  
