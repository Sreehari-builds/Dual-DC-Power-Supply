
# ±9 V Regulated Dual DC Power Supply

## Project Overview

A regulated dual-rail DC power supply developed as part
of the Electronic Devices and Circuits Laboratory
coursework at Amrita Vishwa Vidyapeetham, Bengaluru.

The project focuses on converting a 220 V AC input
into regulated +9 V and -9 V DC outputs with respect
to a common ground.

The circuit incorporates a centre-tapped step-down
transformer, a full-wave bridge rectifier, capacitive
filtering and complementary linear voltage regulators.

The circuit was initially assembled and tested on a
breadboard and subsequently soldered onto a
general-purpose perforated PCB (zero board).

## Objectives

- Design and implement a regulated dual DC power supply.
- Convert AC voltage into DC using full-wave rectification.
- Reduce voltage ripple using filter capacitors.
- Obtain regulated +9 V and -9 V output voltages.
- Understand positive and negative voltage regulators.
- Validate circuit operation through hardware testing.
- Develop practical hardware assembly and soldering skills.

## Components Used

| Component | Specification | Quantity |
|---|---|---|
| Centre-Tapped Transformer | 12-0-12 V | 1 |
| Rectifier Diode | 1N4007 | 4 |
| Positive Voltage Regulator | KA7809CT | 1 |
| Negative Voltage Regulator | LM7909CT | 1 |
| Electrolytic Capacitor | 470 µF, 25 V | 2 |
| Electrolytic Capacitor | 10 µF, 25 V | 2 |
| Ceramic / Film Capacitor | 1 µF, 25 V | 2 |
| Breadboard | General purpose | 1 |
| Perfboard | General purpose | 1 |
| Connecting Wires | Insulated hookup wires | As required |
| Digital Multimeter | Voltage measurement | 1 |

## System Architecture

The system consists of five major functional stages:

1. AC voltage step-down
2. Full-wave bridge rectification
3. Capacitive filtering
4. Positive and negative voltage regulation
5. Regulated dual DC output

## Circuit Diagram

<p align="center">
  <img src="Schematics/Circuit_Diagram.jpeg" width="750" alt="Dual DC Power Supply Circuit Diagram">
</p>

<p align="center">
  <i>Reference schematic — ±9 V regulated dual DC power supply</i>
</p>

Reference schematic source: Circuitspedia (circuitspedia.com).

The schematic specifies 1000 µF bulk filter capacitors,
while the project component list specifies 470 µF.

## Working Principle

### 1. Step-Down Transformer

A 12-0-12 V centre-tapped transformer reduces the
220 V AC mains input to a lower AC voltage.

The centre tap serves as the common ground reference
for the positive and negative output rails.

### 2. Full-Wave Bridge Rectification

Four 1N4007 diodes are connected in a bridge
configuration to convert both half-cycles of the
AC waveform into pulsating DC.

The rectifier provides positive and negative
unregulated DC voltages with respect to the
common ground.

### 3. Capacitive Filtering

Electrolytic filter capacitors smooth the pulsating
DC output by storing charge during voltage peaks
and releasing it between successive peaks.

This reduces voltage ripple before the signal
reaches the voltage regulators.

### 4. Positive Voltage Regulation

The KA7809CT linear voltage regulator converts
the filtered positive DC voltage into a regulated
+9 V output.

### 5. Negative Voltage Regulation

The LM7909CT linear voltage regulator converts
the filtered negative DC voltage into a regulated
-9 V output.

The negative regulator has a different pin
configuration compared to the positive regulator.

### 6. Output Filtering

Additional 10 µF and 1 µF bypass capacitors are
specified at the regulator outputs to improve
transient response and reduce high-frequency noise.

The final circuit provides three output terminals:

- +9 V DC
- Common Ground (GND)
- -9 V DC

## Hardware Implementation

### Breadboard Implementation

The circuit was initially assembled on a breadboard
to verify component connections, regulator pin
configurations and output voltages.

<p align="center">
  <img src="Hardware/Breadboard_Implementation.jpeg" width="500" alt="Breadboard Implementation">
</p>

<p align="center">
  <i>Initial breadboard prototype</i>
</p>

### Perfboard Implementation

After preliminary testing, the circuit was assembled
and soldered onto a general-purpose perforated PCB.

The hardware implementation involved component
placement, soldering, circuit interconnections
and troubleshooting.

<p align="center">
  <img src="Hardware/Perfboard_Top_View.jpeg" width="450" alt="Perfboard Top View">
</p>

<p align="center">
  <i>Top view of the perfboard implementation</i>
</p>

<p align="center">
  <img src="Hardware/Perfboard_Side_View.jpeg" width="450" alt="Perfboard Side View">
</p>

<p align="center">
  <i>Side view of the perfboard implementation</i>
</p>

## Experimental Results

The output voltages were measured using a digital
multimeter and compared with the intended design
values.

### Positive Output Voltage

<p align="center">
  <img src="Results/Positive_Output.jpeg" width="500" alt="Positive Output Voltage Measurement">
</p>

<p align="center">
  <i>Measured positive output voltage: 9.07 V</i>
</p>

### Negative Output Voltage

<p align="center">
  <img src="Results/Negative_Output.jpeg" width="500" alt="Negative Output Voltage Measurement">
</p>

<p align="center">
  <i>Measured negative rail voltage magnitude: 8.96 V</i>
</p>

### Summary of Results

| Parameter | Design Target | Measured Magnitude | Deviation |
|---|---|---|---|
| Positive Output | +9.00 V | 9.07 V | 0.78% |
| Negative Output | -9.00 V | 8.96 V | 0.44% |

Both measured voltage magnitudes were within 1%
of their nominal design values.

The experimental readings demonstrate that the
linear voltage regulators produced outputs close
to the intended ±9 V levels.

The readings were obtained from the multimeter
photographs documented in the project report.

## Applications

- Operational amplifier circuits
- Analog signal processing circuits
- Instrumentation amplifier circuits
- Analog filter circuits
- Low-power dual-supply electronic circuits
- Electronics laboratory experiments

## Skills Developed

- Analog circuit design
- AC-to-DC conversion
- Full-wave bridge rectification
- Capacitive filtering
- Linear voltage regulation
- Electronic component selection
- Breadboard prototyping
- Soldering and perfboard assembly
- Circuit testing and troubleshooting
- Digital multimeter measurements
- Technical documentation

## Limitations

- Linear voltage regulators dissipate excess
  electrical energy as heat.
- Thermal management is required for higher
  load currents.
- The maximum continuous output current has
  not been experimentally verified.
- Detailed output ripple measurements and
  load regulation data are not documented.
- The output voltages are fixed at ±9 V.
- The prototype does not include a protective
  enclosure.

This is an educational laboratory prototype.
The mains-voltage section requires appropriate
electrical isolation, protection and safe handling.

## Future Improvements

- Develop a dedicated PCB layout.
- Introduce suitable heat sinks for the regulators.
- Add fuse protection and power indicators.
- Incorporate a protective enclosure.
- Perform detailed load regulation testing.
- Measure output ripple using an oscilloscope.
- Evaluate thermal performance under load.
- Implement adjustable output voltages using
  LM317 and LM337 voltage regulators.

## Academic Information

Institution: Amrita Vishwa Vidyapeetham, Bengaluru

Department: Electronics and Communication Engineering

Programme: B.Tech Electronics and Communication Engineering

Semester: II

Course: Electronic Devices and Circuits Lab (23ECE111)

Project Date: May 2026

## Contributors

- Sreehari P
- Sudip Saraan P.S
- Tamanna J.R

All team members collaboratively contributed to
circuit design, component selection, breadboard
prototyping, soldering, hardware testing and
technical documentation.

## Documentation

The detailed project report contains the circuit
architecture, component specifications, working
principle, hardware photographs and experimental
observations.

[View Project Report](Documentation/Project_Report.pdf)
