# Lab Report 2: Basic Circuits

* Benjamin Lin
* Avis Chen

  02/10/2025

# Lab Summary

In this lab, we applied fundamental principles of circuits, focusing on testing Kirchhoff's Voltage Law (KVL), Kirchhoff's Current Law (KCL), and Thevenin's theorem through superposition. We also practiced soldering to produce a series circuit. Overall, we were able to benefit from the material through physically applying concepts learned in previous classes.

# Methods/Tests: 

This lab will require the following equipment:
* 1 Digital Multimeter
* 1 DC Power Supply
* 1 Soldering Station
* Tin-Copper Solder
* 1 Protoboard (for the soldered circuit in part 1)
* 1 Breadboard (for the modifiable circuit in part 2)
* Resistors: 1kΩ, 2x 2.2kΩ, 4.7kΩ, 6.8kΩ, 15kΩ, 220kΩ
* Safety glasses

### Part 1: Series Circuit

Before beginning the lab, measure and record the resistance values of all resistors used to confirm that they are within specification.

_Objective 1: Learn soldering techniques by building a simple circuit on a solder breadboard._

The first circuit in this lab is constructed on a protoboard. Unlike the breadboards we have previously used, protoboards require components to be soldered to their surface. The best practice is to push components flush to the top surface of the protoboard and then solder the underside. A diagram for the circuit used in part 1 is shown below. 

![](https://github.com/bean-lin/BAE305-SP25-Lab2/blob/7dcd838bb31c91b14be2b1c8c2dc2ff6e5c47c32/Part%201%20Circuit%20Diagram.png)

_Image 1: Series circuit diagram for Section 1 retrieved from Lab 2 manual_

A note on safety: Keep in mind that you should at no point touch the heated element or anything that the heated element has touched recently with your bare skin; metal elements will stay hot and burn you even when not powered. 

When assembling the circuit, follow the following steps to solder components to the breadboard.
1. Prepare the soldering station by powering it on and setting the temperature to approximately 650&deg;s Fahrenheit. 
2. While the heating element raises to temperature, lightly dampen the sponge with water.
3. Once hot, tin the tip pressing some solder to the tip of the soldering iron. The solder should melt quickly and adhere to the tip without dripping. Adjust the temperature up or down accordingly if this is not the case.
4. Press the tip of the soldering iron to the base of the wire.
5. With the soldering iron still against the wire, press a small amount of solder into the connection between the soldering iron and the wire.
6. Lift smoothly and check connections, the end result should be a small, smooth dome that resembles the shape of a volcano.
7. Clean the tip of the soldering iron by wiping it against the damp sponge.
8. Repeat steps 3-7 for each connection point until the circuit is complete.


![](https://github.com/bean-lin/BAE305-SP25-Lab2/blob/7dcd838bb31c91b14be2b1c8c2dc2ff6e5c47c32/Lab2Im2.JPG)

_Image 2: Example of soldering on a pull-through board_

If any connections need to be redone, the connection can be melted with the tip of the soldering iron. After all connections are soldered to the protoboard, you may optionally trim the excess legs with wire cutters. 

Now that the circuit is complete, connect the circuit to the DC power supply and measure voltage drop across each component using the DMM.

_Objective 2: Analyze a circuit to verify Kirchhoff’s voltage law (KVL) and Kirchhoff’s current law (KCL), and to apply Thevenin’s and superposition theorems to the analysis of electrical circuits._

Using the soldered circuit, we will use KVL to sum the voltage drops and source across a loop to validate that it sums to 0.

### Part 2.1: KCL

For the second part of the lab, the following circuit will need to be constructed on the non-soldering breadboard. 

![](https://github.com/bean-lin/BAE305-SP25-Lab2/blob/7dcd838bb31c91b14be2b1c8c2dc2ff6e5c47c32/Part%202.1%20Circuit%20Diagram.png)

_Image 3: Section 2 schematic (With load $R_5$) retrieved from Lab 2 manual._

To satisfy objective 2, we will need to consider $$R_5$$ to be the load on our Thevenin circuit and apply KCL and superposition to simplify the circuit. Measure the voltage drop and current through $$R_5$$ and then remove the load ($$R_5$$). 

After removing the load resistor, measure and calculate the current flowing through each arm of the circuit. By representing Ohm's Law ($V = IR$) using matrix operators, Kirchoff's Current Law can be solved easily. Generically, this would look like:

```math
\begin{bmatrix} R \end{bmatrix}\begin{bmatrix} I \end{bmatrix} = \begin{bmatrix} V \end{bmatrix}
```

Since current is desired and both resistance and voltage are known, the equation can be rearranged to:

```math
\begin{bmatrix} I \end{bmatrix} = \begin{bmatrix} R \end{bmatrix}^{-1} \begin{bmatrix} V \end{bmatrix}
``` 

Inserting known quantities from the Thevenin equivalent circuit shown in Figure 3 results in the following equation:

```math
\begin{bmatrix} I_a \\ I_b \end{bmatrix} = \begin{bmatrix} R_1 + R_2 + R_3 & -R_2 - R_3 \\ -R_2 - R_3 & R_2 + R_3 + R_4 \end{bmatrix}^{-1} \begin{bmatrix} V_a \\ 0 \end{bmatrix}
``` 

Substituting exact values for variables and computing returns the numbers listed in Table 3 of the results section below.  

### Part 2.2: KVL

Continuing with $$R_5$$ removed, measure the voltage drops across $$R_1, R_2, R_3,$$ and $$R_4$$ 

Then we will sum the voltage drops across the resistors to verify that the voltage in each loop sums to 0

### Part 2.3: Thevenin

The purpose of Thevenin equivalents is to reduce a linear circuit to be expressed as one voltage source and resistance component.

For our lab, we considered $$R_5$$ to be the load, so we can simplify the circuit with $$R_5$$ removed. This section will use parallel and series circuit concepts to combine $$(R_2 + R_3)||R_4$$ and allow us to use KCL and KVL to find the load current and voltage with respect to the Thevenin voltage and current.

# Results:

## Section 1: Series Circuit
**Objective 1: Learn soldering techniques by building a simple circuit on a solder breadboard**

![](https://github.com/bean-lin/BAE305-SP25-Lab2/blob/7dcd838bb31c91b14be2b1c8c2dc2ff6e5c47c32/Part%201%20Circuit%20Diagram.png)

_Image 4: Series circuit diagram for Section 1 retrieved from Lab 2 manual, repeated_

![](https://github.com/bean-lin/BAE305-SP25-Lab2/blob/7dcd838bb31c91b14be2b1c8c2dc2ff6e5c47c32/Lab2IM3.JPG)

_Image 5: Example of measuring voltage drop across a resistor_

Our group successfully soldered the circuit. Using the DMM, the following resistance values and voltage drops were measured.

Measured Resistor Values:
| Expected (kΩ +- 5%) | Measured | In Tolerance? (Y/N) |
| ---- | ---- | ---- |
| 1 | 0.998 | Y |
| 2.2 | 2.182 | Y |
| 2.2 | 2.176 | Y |
| 5.1 | 5.01 | Y |
| 4.7 | 4.65 | Y |
| 6.8 | 6.66 | Y |
| 15 | 14.87 | Y |
| 220 | 217.8 | Y |

| Part | Measured (V) |
| ----- | ----- |
| $V_{R1}$ | 1.220 |
| $V_{R2}$ | 2.661 |
| $V_{R3}$ | 6.11 |

Total: 9.991

Expected total: 10V

Current: 1.24 mA

## Section 2: Parallel Circuit

### **2.1) KCL**

![](https://github.com/bean-lin/BAE305-SP25-Lab2/blob/7dcd838bb31c91b14be2b1c8c2dc2ff6e5c47c32/Part%202.1%20Circuit%20Diagram.png)

_Image 6: Section 2 schematic (With load $R_5$) retrieved from Lab 2 manual, repeated._

_Table 1. Measured Load Voltage and Current Across_ $R_{5}$
| Part | Measured |
| ----- | ----- |
| $V_{L}$ | 3.553 V |
| $I_{L}$ | 1.65 mA |

![](https://github.com/bean-lin/BAE305-SP25-Lab2/blob/7dcd838bb31c91b14be2b1c8c2dc2ff6e5c47c32/Part%202.2%20Circuit%20Diagram.png)

_Image 7: Section 2 schematic (Load removed) retrieved from Lab 2 manual._

_Table 2. Currents Comparison_
| Current (mA) | Measured | Calculated |
| ----- | ----- | ---- |
| $I_{1}$ ($I_{R1}$) | 0.51 | 0.489 |
| $I_{2}$ ($I_{R2}$ = $I_{R3}$) | 0.46 | 0.445 |
| $I_{3}$ ($I_{R4}$) | 0.05 | 0.0441 |


### **2.2) KVL**

_Table 3. Voltages Comparison_
| Voltage (V) | Measured | Calculated |
| ----- | ----- | ---- |
| $V_{1}$ | 2.300 | 2.298 |
| $V_{2}$ | 2.995 | 3.025 |
| $V_{3}$ | 6.69 | 6.674 |
| $V_{4}$ | 9.69 | 9.702 |

### **2.3) Thevinin**

_Table 4. Thevenin-Norton Equivalents_
| Component | Calculated |
| ----- | ----- |
| $V_{TH}$ | 9.70 V | 
| $R_{TH}$ | 3.80 kΩ | 
| $I_{N}$ | 2.55 mA | 
| $V_{L}$ | 2.3 V | 
| $I_{L}$ | 1.61 mA | 

# Discussion: 

## Discussion Question 1:
_How much power does each resistor dissipate? Each branch? Total power? Is the power in equal to the power out?_

Using the equation $$P = V \cdot I$$ we can calculate power dissiapted.

| Component | Voltage (V) | Current (mA) | Calculated Power (mW) |
| ----- | ----- | ----- | ----- |
| $P_{R1}$ | 1.220 | 1.240 | 1.513 |
| $P_{R2}$ | 2.661 | 3.301 | 3,301 |
| $P_{R3}$ | 6.110 | 1.240 | 7.576 |

Total Power Dissipated: $P_{total} = 1.513mW + 3.301mW + 7.576mW = 12.39mW$

The total power input matches the sum of power dissipated across resistors which follows the law of conservation of energy.

## Discussion Question 2:
_Does_ $$I_{TH} = I_L? $$

Yes, the value we calculated for $$I_L $$ was equivalent to the measured value of $$I_{TH}. $$ 


# Conclusion: 

In this lab we learned how to solder components to a pull-through protoboard and continued our observations on the behavior of circuits from the previous week. It was found that the resistive elements of a circuit dissipate an amount of power equal to the power supplied to the circuit. Additionally, it was determined that analysis of Thevenin Equivalent Circuits using Kirchoff's Laws produced predicted values that aligned closely with measurements of the original circuit.