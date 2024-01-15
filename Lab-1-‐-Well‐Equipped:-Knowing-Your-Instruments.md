# Lab 1 - Well-Equipped

# By: Noah Lane, Lilly Schlaug 
# Summary
Lab goal; summary of work performed; summary of outcome. The main goal of this lab is to measure and verify the resistance of various resistors, capacitance of various capacitors, the voltage output of the DC power supply and the validity of the function generator's output. For the capacitors and resistors the resistance and capacitance from the manufacturer were documented and then the components actual properties were then tested using a digital multimeter and the results were compared. Similarly all three outputs of the digital multimeter were tested using this same procedure. The main output was tested at 1.5V, 7V, and 12V. The second output was tested at both 3.3V and 5V modes followed by the 12V output. The function generator was then tested using the oscilloscope and the digital multimeter using four different methods: counting the squares on the screen, using the cursors to find the peak amplitude and frequency, the measurement feature, and then using  the digital multimeter. After concluding the lab we found that the resistors generated tolerance values ranging from 0.4% to 6.06% and the capacitors ranged from 1.9% to 5%. The DC power supply had higher percent difference at lower voltage settings which could be an indication of the state of the digital multimeter and the power supply itself. After testing all four methods for the frequency generator, the voltage amplitude was off on all methods by 2V even though the settings on the function generator were set to output 10V. The frequency values also differed by 8.95% to 12.5% which shows the current state that the function generator is in.

# Materials
List materials used in the lab (not the testing equipment, but that used to build the lab project) 22 ohm, 2 kiloohm, 10 kiloohm, and 3.3 megaohm resistors
0.001 microfarad, 0.01 microfarad, 10 microfarad and 100 microfarad capacitors
# Assembly Procedures
Provide basic summary of steps performed in lab (Do not copy and paste from lab assignment.) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.

Resistor/capacitor assembly
1. Record the existing resistance/capacitance running through the cables without any components connected
2. hook positive and negative clips of the digital multimeter to the resistor/capacitor

DC power supply assembly
1. Plug in the unit with the leads connected to the main output and that the leads are not live
2. Set the main output current to minimum to protect circuitry
3. Connect the digital multimeter to the leads and check for any existing voltage

Function generator assembly
1. Turn on function generator and oscilloscope 
2. Connect a 10 kiloohm resistor to the outputs of the function generator
3. Connect the lead of the oscilloscope to the positive terminal of the function generator
4. Adjust the settings of the function generator to 2 kilohertz frequency and 10V amplitude 

I am now including an image as an example: 
![](https://github.com/joedvorak/BAE305-Sp19-Lab1/blob/master/Repository%20Creation.png)
# Test Equipment
List multimeters and other equipment used for testing and creating results.  Digital Multimeter, DC power supply, AC function generator, oscilloscope 
# Test Procedures
How did you test the system to get your results

Resistance/Capacitance Testing
1. Record reading from the digital multimeter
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
What are your results?

The 22ohm,2kiloohm,and 10kiloohm resistor values were within their specified tolerance ranges. The 3.3 megaohm resistor fell outside of the +/- 5% tolerance range with a value of 3.49 megaohms, -6.6% difference from the labeled value.

The capacitors yielded smaller differences when compared to the resistors with tolerance values ranging from 1.9% to 5% difference from their labeled values. the 0.01 and 0.001 microfarad capacitors had tolerance ranges listed of +/- 10% and both fell in this range with 0.0105microfarads(5%) and 0.00103microfarads(3%) respectively.

The DC power supplies main output generated negative percent differences for the 1.5V,7V and 12V settings,1.48V(-1.33%), -6.99V(-0.14%), and 11.99V(-0.08%), increasing in accuracy directly with the increase in voltage levels. The 3.3/5V output generated higher voltages than listed with 3.41V(3.33%) and 5.189V(3.78%) respectively. The 12V output generated 12.01V(0.08%) which was off by 0.02V from the main output value for 12V.

The four methods used to measure the function generator output all resulted in different values. The amplitude voltage for each method measured out to roughly 12V which is off by 2V from the output setting on the function generator. The resulting frequency values also varied for each method resulting in values from 2.17 to 2.25 kilohertz. The method that resulted in readings closest to the set values on the function generator was using the digital multimeter that measured a 11.68V(16.81%) amplitude and 2.17(8.95%) kilohertz frequency.

# Discussion
Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?
Discussion Question 1: Do the instruments agree with each other? Why? 
For the DC power supply the measurements do not agree with each other. This could be a result of the the main outlet not having a fixed setting and experiencing connection losses in the system resulting in a decreased power output. It is also possible that the digital multimeter through its continued use now has difficulty producing accurate measurements at lower voltages.
Discussion Question 2: Do the instruments agree? Why? 
For the function generator, not only did the amplitude and frequency measurements vary between each testing method but they also differed from the settings of the generator itself. The output voltage of the function generator was set to 10V but registered approximately 12V for all four methods. This could be the result of the function generator being in poor condition. The frequencies measured were all above the 2 kilohertz that the generator was set to as well but with lower percent differences overall with the most accurate readings resulting from the measurement tool and the digital multimeter reading. The larger differences between the counting squares method and using cursors could be due to operator error.  
