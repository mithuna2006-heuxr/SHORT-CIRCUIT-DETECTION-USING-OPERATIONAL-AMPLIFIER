# Short Circuit Detection System

## Project Overview

The **Short Circuit Detection System** is an electronics prototype intended to identify an abnormal low-resistance condition in a test circuit and indicate the detected status using LEDs. The prototype uses an LM358 operational amplifier, an LM317 voltage regulator, a relay, a potentiometer, and a 9 V battery supply.

> \*\*Important:\*\* The circuit diagram prepared for this project is illustrative, not a verified build-ready schematic. Confirm the circuit connections, component ratings, and relay-driver stage before assembling or powering the circuit. The LM358 output should not drive a relay coil directly.

## Objectives

* Detect an abnormal short-circuit condition in a test circuit.
* Compare the sensed voltage with an adjustable reference level.
* Indicate the circuit status using LEDs.
* Use a relay as a switching element, with a suitable driver stage.

## Components Required

|S. No.|Component|Quantity / Rating|
|-:|-|-|
|1|Operational amplifier|LM358|
|2|Voltage regulator|LM317|
|3|Relay|As selected for the supply and load|
|4|Resistors|1 Ω, 1 Ω (as listed)|
|5|Capacitor|1000 µF|
|6|LEDs|2|
|7|Battery|9 V|
|8|Battery connector|1|
|9|Potentiometer|4.7 kΩ|
|10|Push button|1|
|11|Test wires|As required|

## Block-Level Operation

1. **Power supply:** A 9 V battery provides the input supply. A push button is used to switch the prototype on.
2. **Voltage regulation:** The LM317 is intended to provide a regulated supply. Its output voltage must be set and checked for the actual circuit requirements.
3. **Sensing:** Test wires connect to the circuit under test. The sensing network develops a voltage related to the test condition.
4. **Comparison:** The LM358 is used as a comparator in the proposed design. The 4.7 kΩ potentiometer is intended to adjust the reference threshold.
5. **Switching:** The comparator output controls a relay through an appropriate transistor or other rated driver stage. A flyback diode is normally required across a DC relay coil.
6. **Indication:** Two LEDs are intended to show the normal and short-circuit states. Their final wiring and current-limiting resistors must be verified.

## Working Principle

When the prototype is powered, the sensing section monitors the test connection. The LM358 compares the sensed voltage with the reference level set by the potentiometer. When the sensed level crosses the selected threshold, the output changes state and the relay-driver stage can switch the relay. The LED indicators then show the corresponding status, according to the verified final wiring.

The exact threshold, relay state, and LED behavior depend on the completed circuit connections and component values.

## Circuit Diagram

Refer to the accompanying circuit diagram for the proposed arrangement of the LM317, LM358, sensing resistors, potentiometer, relay, capacitor, LEDs, push button, and 9 V battery.

## Connections

The following is a **functional connection overview**, not a pin-to-pin wiring guide. The exact wiring must be checked against the datasheets and a verified schematic before power is applied.

|Section|Connection overview|
|-|-|
|Battery and switch|Connect the 9 V battery positive terminal to the push-button input. The battery negative terminal is the circuit's common ground.|
|LM317 regulator|Connect the switched battery positive supply to the LM317 input. Connect the regulator ground/adjustment network as required by the verified regulator design. Use the regulated output as the circuit supply only after measuring and confirming its voltage.|
|1000 µF capacitor|Connect across the appropriate supply rails with correct polarity. The capacitor's positive terminal goes to the positive rail and its negative terminal to ground, if used as a polarized supply capacitor.|
|LM358|Connect the supply rails to the LM358 power pins (pin 8 to positive supply and pin 4 to ground). The two input pins are pins 2 and 3; pin 1 is the output of amplifier A. Confirm the intended comparator input arrangement from the final schematic.|
|4.7 kΩ potentiometer|Use it as an adjustable reference only according to the verified LM317/LM358 circuit. Do not assume the wiper or end-terminal connections from the illustrative drawing.|
|Sensing resistors and test wires|Connect the two 1 Ω resistors and test wires according to the validated sensing network. Confirm resistor power ratings and safe test current; do not use the battery or an unrestricted supply to create a short-circuit test.|
|Relay|Drive the relay coil through a suitable transistor/driver stage controlled by the LM358 output. Do not connect the relay coil directly to the LM358 output. For a DC coil, fit a correctly rated flyback diode across the coil, observing polarity.|
|LEDs|Connect each LED with its own correctly calculated series current-limiting resistor. The final polarity and which status each LED indicates depend on the completed relay/contact wiring.|

### Connection checks before powering

1. Keep the battery disconnected while wiring.
2. Verify the LM317 and LM358 pinouts for the exact package using their datasheets.
3. Check that the LM317 output voltage is suitable for the LM358 and relay-driver circuit.
4. Confirm the relay coil voltage/current rating and add a suitable driver and flyback diode.
5. Verify LED series resistors, capacitor polarity, resistor wattage, and common-ground connections.
6. Have the complete schematic checked by an electronics instructor or technician before applying power.

**Safety:** The component list and illustrative diagram do not provide enough information to establish exact pin-to-pin connections or a safe operating current. Do not connect this prototype to mains electricity or deliberately short a battery or power source.

## Testing and Calibration

1. Check all connections against a verified schematic while the battery is disconnected.
2. Confirm the LM317 output voltage with a multimeter before connecting the remaining circuit.
3. Verify the LM358 pin connections and supply limits using its datasheet.
4. Check the relay coil voltage and current requirements. Use a suitable driver and flyback protection.
5. Add correctly rated current-limiting resistors for the LEDs.
6. Calibrate the potentiometer using a safe, current-limited test setup.
7. Test normal and fault-indication behavior without deliberately creating a high-current short.

## Safety Notes

* Do not intentionally short the 9 V battery or any power source.
* Do not connect the prototype directly to mains electricity.
* A 1 Ω resistor can carry substantial current and dissipate significant power; verify its power rating and suitability before use.
* Confirm the capacitor polarity and voltage rating.
* The listed component values alone are not enough to establish a safe, working circuit. Have the schematic checked by a qualified electronics instructor or technician before powering it.

## Expected Outcome

After the circuit is correctly designed, assembled, and calibrated, it is intended to distinguish between normal and short-circuit conditions and provide a visual indication through the two LEDs. The relay can provide a switching output when driven by a suitable driver circuit.

## Conclusion

The Short Circuit Detection System demonstrates the use of voltage regulation, voltage comparison, sensing, relay switching, and LED indication in an electronics prototype. Final performance depends on validating the circuit topology, component ratings, and calibration.

