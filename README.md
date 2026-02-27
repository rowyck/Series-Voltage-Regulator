# Series Pass Linear Voltage Regulator

## Overview

This project presents the design and analysis of a **linear voltage regulator with a series pass element (Series Pass Regulator – SPR)**.
The regulator maintains a stable output voltage despite variations in input voltage and load current.

The design includes:

* Adjustable output voltage
* Error amplifier with differential stage
* Current mirror biasing
* Overcurrent protection
* Thermal protection
* LED indication for input and output presence

The entire system is implemented using discrete components.

---

## Design Specifications

* **Adjustable output voltage:** 7 V – 14 V
* **Input voltage range:** 25.2 V – 28 V
* **Load resistance:** 700 Ω
* **Maximum current limit:** 0.4 A
* **Thermal drift:** < 2 mV/°C
* **Minimum open-loop gain:** ≥ 200
* **Operating temperature range:** 0 °C – 70 °C

---

## System Architecture

The regulator consists of the following functional blocks:

### 1. Voltage Reference (REF)

* 5.6 V Zener diode
* Chosen for improved temperature stability
* Biased with approximately 5 mA for proper regulation

### 2. Biasing Circuit (CP)

* Provides stable current for the Zener diode
* Uses a PNP transistor and LED reference branch
* Ensures stable operation across the input voltage range

### 3. Error Amplifier (EA)

* Differential NPN transistor pair
* Upper and lower current mirrors
* Provides high open-loop gain
* Controls the series pass transistor

### 4. Series Pass Element (SPR)

* Power transistor operating in active region
* Regulates the voltage by adjusting conduction
* Dissipates the power difference between input and output

### 5. Overcurrent Protection (OCP)

* Current sensing resistor: ~1.73 Ω
* Current limit based on VBE threshold
* Imax ≈ 0.375 A

Prevents excessive current during short-circuit conditions.

### 6. Thermal Protection (OTP)

* NPN transistor placed thermally close to the pass transistor
* Detects temperature increase through VBE variation
* Reduces drive when temperature approaches 100 °C

### 7. Negative Feedback Network (NFN)

Output voltage is defined by a resistive divider and a potentiometer:



* 10 kΩ potentiometer allows adjustment between 7 V and 14 V

---


## Power Considerations

Worst-case voltage across pass transistor:

* VCEmax ≈ 21 V

Worst-case collector current:

* IC ≈ 35 mA

Resulting maximum dissipation:

* P ≈ 0.74 W

Thermal management is required.

---

## LED Indicators

* Input voltage presence indicator
* LED current: 5–15 mA

---

## Design Highlights

* Zener-based reference for simplicity and stability
* Differential amplifier for high sensitivity
* Current mirrors for improved gain and bias control
* Purely analog protection mechanisms
* Adjustable output through feedback network

---

## Documentation

Full design calculations and analysis are available in the project documentation:

`Documentatie_P1_psf.pdf`

---
