## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | ARVIND R S | **Reg. No.:** | 26017022 |
|---|---|---|---|
| **Date:** | 04.12.2026 | **Batch / Section:** | 19EE305-260DJ153 |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1278" height="616" alt="a9cc5cec-82a2-4e45-81e1-f819d8dc836e" src="https://github.com/user-attachments/assets/f693363d-edb7-43b3-8e2f-780c6a4e1b4a" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1272" height="598" alt="d91d3641-c32b-49b1-ab60-9fd98b3080ab" src="https://github.com/user-attachments/assets/541b5228-6b2f-4213-921f-0bb8641f84f8" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1280" height="573" alt="54d5e7ac-89ad-48b7-8731-f1304e1358eb" src="https://github.com/user-attachments/assets/e16b365d-2fa3-42b6-b7b4-ba470f17ad4f" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1280" height="668" alt="eb2fe74c-45e5-47ea-83ae-1cfe7d91e31e" src="https://github.com/user-attachments/assets/92857be7-ec78-4229-9acb-47da7ce10fbf" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100V | 16.68V | 27.8V | 55.6V | 100.05V |
| Practical | 100V | 16.7V | 27.8V | 55.6V | 100.1V |

### B. KCL – Current measurements

| S. No. | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|
| Theoritical | -1.48A | 1.85A | 0.56A | 52.63A |
| Practical | 1.58A | 0.05A | 0.53A | 52.6A |

## CALCULATIONS


### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1600" height="1200" alt="273048df-07ee-46fa-af7c-f89c5dd88588" src="https://github.com/user-attachments/assets/b81ca1c4-2c97-4c90-b1a7-c71d39cca1b5" />
<img width="1200" height="373" alt="3456c3ba-45e8-400d-91ce-6e7b85dca4e1" src="https://github.com/user-attachments/assets/5fd7942c-3f69-4241-834a-00afeb102a57" />



**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.


<img width="1200" height="1245" alt="49e0cc2a-5ba8-4690-8d04-235e6faf8871" src="https://github.com/user-attachments/assets/61480895-b000-4c87-aaec-8ee7f74a9d30" />
<img width="1600" height="1200" alt="2cc474e3-5ceb-4437-bf92-82c46f59fc23" src="https://github.com/user-attachments/assets/9b89e7e8-61a5-4189-9cf0-2dcfc70b3929" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
