# 4bit_ripple_carry_adder
# 4-Bit Ripple Carry Adder (Verilog RTL)

Structural Verilog RTL design, elaboration, and behavioral verification of a **4-Bit Ripple Carry Adder (RCA)** built hierarchically from four cascaded 1-bit Full Adder (`FA`) modules and verified in **Xilinx Vivado**.

---

## 1. Architecture Overview

The 4-bit Ripple Carry Adder computes the 4-bit sum `sum[3:0]` and carry-out `carry` of two 4-bit unsigned inputs `a[3:0]` and `b[3:0]` with an input carry `cin`. Four 1-bit Full Adders (`fa0` through `fa3`) are instantiated structurally, propagating each stage's carry-out (`c[0]`, `c[1]`, `c[2]`) to the next bit stage.

### 1-Bit Full Adder Boolean Equations (`FA.v`)
$$S = A \oplus B \oplus C_{\text{in}}$$
$$C_{\text{out}} = (A \cdot B) + (B \cdot C_{\text{in}}) + (C_{\text{in}} \cdot A)$$

---

## 2. Module Port Descriptions

### Top Module: `ripple_carry_adder` (`ripple_carry_adder.v`)
| Port | Direction | Width | Description |
| :--- | :---: | :---: | :--- |
| `a` | Input | 4-bit `[3:0]` | First 4-bit operand |
| `b` | Input | 4-bit `[3:0]` | Second 4-bit operand |
| `cin` | Input | 1-bit | Input carry |
| `sum` | Output | 4-bit `[3:0]` | 4-bit sum output |
| `carry` | Output | 1-bit | Final carry-out (`Cout`) |

### Sub-Module: `FA` (`FA.v`)
| Port | Direction | Width | Description |
| :--- | :---: | :---: | :--- |
| `A`, `B`, `Cin` | Input | 1-bit | Single-bit operands and carry-in |
| `S`, `C` | Output | 1-bit | Single-bit sum and carry-out |

---

## 3. RTL Elaborated Schematics (Vivado)

### 1-Bit Full Adder (`FA`)
* **Elaborated Resources:** 7 RTL cells (`2 × RTL_XOR`, `3 × RTL_AND`, `2 × RTL_OR`), 5 I/O ports, 10 nets.

![1-Bit Full Adder RTL Schematic](Schematic_Full_adder.png)

### 4-Bit Ripple Carry Adder (`ripple_carry_adder`)
* **Hierarchy:** Four cascaded `FA` instances (`fa0` → `fa1` → `fa2` → `fa3`) connected via internal carry bus `c[2:0]`.

![4-Bit Ripple Carry Adder RTL Schematic](Schematic_ripple_carry_adder.png)

---

## 4. Verification & Simulation Results

The design is verified using `ripple_carry_adder_tb.v` (`timescale 1ns/1ps`) across six directed test vectors covering zero input, basic addition, carry-in propagation, maximum value overflow, and full ripple carry-out.

### Test Vectors & Observed Results
| Time (ns) | `a` (Bin / Hex / Dec) | `b` (Bin / Hex / Dec) | `cin` | `sum` (Hex / Dec) | `carry` | Expected Total | Status |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 – 10 | `0000` / `0` / 0 | `0000` / `0` / 0 | `0` | `0` / 0 | `0` | 0 | ✅ |
| 10 – 20 | `0001` / `1` / 1 | `0010` / `2` / 2 | `0` | `3` / 3 | `0` | 3 | ✅ |
| 20 – 30 | `0101` / `5` / 5 | `0011` / `3` / 3 | `1` | `9` / 9 | `0` | 9 | ✅ |
| 30 – 40 | `1111` / `f` / 15 | `1111` / `f` / 15 | `1` | `f` / 15 | `1` | 31 (`16 + 15`) | ✅ |
| 40 – 50 | `1010` / `a` / 10 | `0101` / `5` / 5 | `0` | `f` / 15 | `0` | 15 | ✅ |
| 50 – 60 | `1100` / `c` / 12 | `0011` / `3` / 3 | `1` | `0` / 0 | `1` | 16 (`16 + 0`) | ✅ |

### Simulation Waveform
![4-Bit Ripple Carry Adder Simulation Waveform](Simulation_result.png)

---

## 5. Repository Structure

```text
4bit_ripple_carry_adder/
├── FA.v                               # 1-bit Full Adder RTL (dataflow)
├── ripple_carry_adder.v               # 4-bit Ripple Carry Adder top module (structural)
├── ripple_carry_adder_tb.v            # Directed Verilog testbench
├── Schematic_Full_adder.png           # Vivado RTL schematic of 1-bit FA
├── Schematic_ripple_carry_adder.png   # Vivado RTL schematic of 4-bit RCA
├── Simulation_result.png              # Behavioral simulation waveform
└── README.md                          # Project documentation
