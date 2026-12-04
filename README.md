## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |Charu suruthika  | **Reg. No.:** | 26019604 |
|---|---|---|---|
| **Date:** | 4/12/2026| **Batch / Section:** | ODD JUNIOR|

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
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/2bd7e443-f54c-4aa3-9548-5dd14ae06247" />
OUTPUT:
<img width="1053" height="781" alt="image" src="https://github.com/user-attachments/assets/745fc84d-d1e4-4b52-8d77-9627777ffc03" />




### B. KCL circuit diagram

<img width="740" height="632" alt="image" src="https://github.com/user-attachments/assets/e194ec4d-7abe-4716-a40a-2cb0017d8f57" />

OUTPUT:
<img width="1402" height="1599" alt="670785045-5372fdf0-7f2e-4a0b-94ef-f3aa2f2e4cbe" src="https://github.com/user-attachments/assets/9d3e0533-38f6-4c57-9a39-9e7a115e6926" />
<img width="716" height="643" alt="image" src="https://github.com/user-attachments/assets/331127e2-8f1e-456d-a233-123d0464e97d" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1053" height="781" alt="image" src="https://github.com/user-attachments/assets/69ebdaab-a45a-4eb3-9285-aad4dbf10e43" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="716" height="643" alt="image" src="https://github.com/user-attachments/assets/6bb636ed-186a-40bf-a1af-07f8cd505498" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |  |  |  | | |
| Practical | | | | | |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | | | | | | |
| Practical | | | | | | |

## CALCULATIONS

### A. KVL
<img width="1402" height="1599" alt="image" src="https://github.com/user-attachments/assets/0e2d39b9-35b6-4a58-bf4f-b3ace5096e1e" />

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

*[ Paste the KVL calculation screenshot here ]*

**Figure 5:** KVL calculation

### B. KCL
<img width="1438" height="1599" alt="image" src="https://github.com/user-attachments/assets/26361ea7-6527-41ca-9d6c-3da3e6805c0a" />

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

*[ Paste the KCL calculation screenshot here ]*

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
