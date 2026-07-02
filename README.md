# 🔐 Digital Door Lock System using Verilog HDL

## Project Overview

This project implements a **Digital Door Lock System** using **Verilog HDL**. The design uses a **Finite State Machine (FSM)** to authenticate a predefined 4-bit password. A correct password unlocks the system, while three consecutive incorrect attempts permanently lock the system until a reset signal is applied.

The project was developed to strengthen my understanding of digital electronics, sequential logic, and hardware description languages.

---

## Features

* 4-bit password verification
* FSM-based architecture
* Three incorrect attempt limit
* Unlock indicator
* Lock indicator
* Reset functionality
* Complete Verilog testbench
* Simulation using ModelSim

---

## Project Structure

```text
Digital-Door-Lock-System/
│
├── rtl/
│   └── door_lock.v
│
├── testbench/
│   └── tb_door_lock.v
│
├── waveforms/
│   └── simulation.png
│
├── docs/
│   └── fsm_diagram.png
│
├── README.md
└── LICENSE
```

---

## Inputs

| Signal        | Description             |
| ------------- | ----------------------- |
| clk           | System clock            |
| reset         | Resets the system       |
| enter         | Confirms password entry |
| password[3:0] | 4-bit input password    |

---

## Outputs

| Signal | Description                                     |
| ------ | ----------------------------------------------- |
| unlock | High when the correct password is entered       |
| lock   | High after three consecutive incorrect attempts |

---

## Working Principle

1. The system starts in the **IDLE** state.
2. When the user presses **Enter**, the password is checked.
3. If the password matches the stored password, the **unlock** signal becomes high.
4. If the password is incorrect, the failed-attempt counter increases.
5. After three consecutive incorrect attempts, the system enters the **LOCKED** state.
6. The **Reset** signal restores the system to its initial state.

---

## FSM States

* IDLE
* CHECK
* UNLOCK
* LOCKED

---

## Tools Used

* Verilog HDL
* ModelSim
* GTKWave (optional)

---

## Simulation

Run the simulation using your preferred Verilog simulator and verify:

* Password comparison
* Unlock signal
* Lock signal
* FSM state transitions

Capture the waveform and place it in the `waveforms` folder.

---

## Concepts Covered

* Verilog HDL
* Finite State Machines (FSM)
* Sequential Logic
* Password Authentication
* Digital System Design
* Hardware Simulation

---

## Future Enhancements

* Configurable password
* Keypad interface
* Alarm/Buzzer output
* LCD display
* Password change functionality
* FPGA implementation

---

## Author

**Kartik Goswami**

Electronics Engineering Student | Learning Digital Design, Embedded Systems, Verilog HDL, C++, and Arduino
