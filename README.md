## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | vishva s | **Reg. No.:** |26007418  |
|---|---|---|---|
| **Date:** |4/12/26 | **Batch / Section:** |26ODJ102 |

---

# AIM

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

<img width="1280" height="1137" alt="WhatsApp Image 2026-12-03 at 1 44 09 PM" src="https://github.com/user-attachments/assets/774665bc-c123-4c35-a8d1-4df65132d991" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1280" height="1027" alt="WhatsApp Image 2026-12-03 at 1 44 19 PM" src="https://github.com/user-attachments/assets/5982093a-80b9-4f2b-ac8d-deea2abae041" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1576" height="866" alt="Screenshot 2026-10-10 102956" src="https://github.com/user-attachments/assets/f91134a9-f9a6-4dd5-b756-4676eeba5258" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1577" height="827" alt="Screenshot 2026-10-10 104046" src="https://github.com/user-attachments/assets/c96376ff-5ccf-482f-af1f-d3c6dff40909" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 | 1668 | 27.8 | 55.6| 100.05|
| Practical | 100 | 16.7 | 27.8 | 55.6 | 100.1 |

### B. KCL – Current measurements

| S. No. | I30(A) | I50 (A) | I100 (A) | VA (A) | 
|:---:|:---:|:---:|:---:|:---:|
| Theoritical | -1.48 | 1.85 | 0.56 | 52.63 | 
| Practical | 1.58 | 1.05 | 0.53 | 52.6 | 

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="687" height="1100" alt="WhatsApp Image 2026-12-03 at 2 09 54 PM" src="https://github.com/user-attachments/assets/33c8ef73-0bc2-4afd-9875-f1b0431ae0dd" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="639" height="1100" alt="WhatsApp Image 2026-12-03 at 2 10 00 PM" src="https://github.com/user-attachments/assets/fb0070e7-da46-4413-bc9f-d3965179d647" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
