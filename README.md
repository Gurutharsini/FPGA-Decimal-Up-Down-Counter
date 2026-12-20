# FPGA Decimal Up/Down Counter using Verilog | Basys 3

## 📌 Project Overview

This project implements a **Decimal Up/Down Counter** using Verilog HDL on the **Digilent Basys 3 FPGA Development Board**.

The counter supports both up-counting and down-counting operations, with direction selection using a slide switch. A push button is used to reset the counter.

The counting output is displayed on the onboard seven-segment display.

## ✨ Features

- Decimal counting from 0 to 9.
- Up-counting and down-counting modes.
- Direction selection using a slide switch.
- Push-button reset functionality.
- 1-second counting interval.
- Seven-segment display output.
- Implemented and tested on Basys 3 FPGA hardware.

## 🛠️ Hardware Requirements

- Digilent Basys 3 FPGA Development Board
- USB Programming Cable
- Computer

## 💻 Software Requirements

- Xilinx Vivado Design Suite
- Verilog HDL

## ⚙️ Working Principle

1. The 100 MHz onboard clock is used as the system clock.
2. A clock divider generates the one-second counting interval.
3. A slide switch selects the counting direction.
4. In up-counting mode, the counter increments from 0 to 9 and repeats.
5. In down-counting mode, the counter decrements from 9 to 0 and repeats.
6. A push button resets the counter.
7. The seven-segment display shows the current counter value.

## 📂 Project Files

| File Name | Description |
|---|---|
| `updown_counter.v` | Main Verilog source code |
| `updown_counter_constraints.xdc` | FPGA pin assignment constraints |
| `WhatsApp Image 2026-12-17 at 8.46.58 PM.jpeg` | Hardware implementation photograph |
| `WhatsApp Video 2026-12-17 at 8.47.01 PM.mp4` | Hardware demonstration video |

## 📸 Hardware Implementation

The following image shows the hardware implementation of the Decimal Up/Down Counter on the Basys 3 FPGA board.

![FPGA Hardware Implementation](WhatsApp%20Image%202026-12-17%20at%208.46.58%20PM.jpeg)

## 🎥 Project Demonstration

Watch the uploaded demonstration video:

[Click here to view the FPGA implementation video](WhatsApp%20Video%202026-12-17%20at%208.47.01%20PM.mp4)

## 🚀 How to Run the Project

1. Open Xilinx Vivado.
2. Create a new RTL project.
3. Select the Basys 3 FPGA board.
4. Add `updown_counter.v` as the Verilog source.
5. Add `updown_counter_constraints.xdc` as the constraints file.
6. Run Synthesis.
7. Run Implementation.
8. Generate the Bitstream.
9. Program the Basys 3 FPGA board.
10. Test the up/down counting operation using the slide switch and reset button.

## 🎯 Learning Outcomes

- Understanding Verilog HDL programming.
- Digital counter design using FPGA.
- Clock division techniques.
- Seven-segment display interfacing.
- FPGA synthesis and implementation using Vivado.
- Practical hardware implementation and testing.

## 👨‍💻 Author

**FPGA & Verilog HDL Project**

Implemented using Digilent Basys 3 FPGA Development Board.
