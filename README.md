# Computer Organization Project – Datapath & Control Design

## 📌 Description
This project focuses on designing and implementing a simplified processor datapath as part of a Computer Organization course.
The design integrates core processor components such as the ALU, Control Unit, Program Counter, and Memory.

The project was implemented using a digital logic simulation tool and aims to demonstrate how instructions are executed at the hardware level.

---

## 🧩 Project Components

### 🔹 Arithmetic Logic Unit (ALU)
- Performs arithmetic and logical operations
- Controlled by ALU control signals
- Implemented as a separate module

### 🔹 Control Unit (CU)
- Generates control signals for datapath components
- Coordinates instruction execution
- Manages operation flow within the processor

### 🔹 Program Counter (PC) Control
- Handles instruction sequencing
- Updates the PC based on control signals
- Supports proper instruction flow

### 🔹 Memory
- Stores instructions and/or data
- Interfaces with the datapath during execution

### 🔹 Datapath
- Connects ALU, registers, memory, and control signals
- Implements the complete data flow of the processor

---

## 📂 Files
- `1221160_1222600_1221469.circ` – Processor datapath and control circuit
- `ALU.txt` – ALU design and logic
- `control1.txt` – Control unit logic
- `fillCU.txt` – Control signal configuration
- `PCCONTROL.txt` – Program counter control logic
- `memFile.txt` – Memory initialization file

---

## 🛠️ Technologies & Tools
- Digital logic design
- Datapath and control design
- Logisim (or similar logic simulator)

---

## 🎯 Learning Outcome
This project provides hands-on experience in processor organization, showing how hardware components interact to execute instructions and reinforcing core concepts such as datapath design, control signal generation, and instruction-level execution.
