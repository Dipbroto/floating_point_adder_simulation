# 16-bit Floating-Point Adder Simulation

Design and simulation of a **16-bit half-precision floating-point adder** in **Logisim-evolution v4.1.0** for **CSE 210 (Computer Architecture Sessional)** at BUET (January 2026 term, **Section B1 — Group 6**).

The design supports exponent comparison and alignment, addition/subtraction, leading-one normalization, **Guard/Round/Sticky (GRS) rounding**, special-case handling (`NaN`, `±∞`), and **Overflow / Underflow / Zero** flags using modular subcircuits.

## Number Format (16-bit Half-Precision)

| Field | Bits | Width | Notes |
| :--- | :---: | :---: | :--- |
| **Sign** | `[15]` | 1 bit | `0` = positive, `1` = negative |
| **Exponent** | `[14:10]` | 5 bits | Biased with **Bias = 15** |
| **Fraction** | `[9:0]` | 10 bits | Implicit leading `1.` for normalized numbers |

## Architecture & Subcircuits (`B1_Group6/final_design_group6.circ`)

Open **`step1`** as the top-level circuit (it instantiates `control`, `step_2`, `step3`, and `step4` and handles final result multiplexing and flags).

| Subcircuit | Role |
| :--- | :--- |
| `step1` | **Top-level circuit** — unpacks inputs `A[15:0]` / `B[15:0]`, compares exponents (`comp_exp`, `diff_exp[4:0]`), detects `NaN` / `Inf` special cases, connects pipeline stages, and outputs `sign_final`, `exp_final[4:0]`, `fraction_final[9:0]`, plus `nan_flag`, `inf_flag`, `overflow_final`, `underflow_final`, `zero_final` |
| `control` | Register bank (11 registers) and `LeadingOne15_GRS` controller coordinating shift amounts, increment/decrement signals, and flags across stages |
| `step_2` | Selects larger/smaller operands, aligns the smaller significand using `StickyShiftRight17`, and runs add/subtract via `ALU15` |
| `StickyShiftRight17` | 17-bit right shifter preserving the **sticky bit** for accurate rounding |
| `ALU15` | 15-bit adder/subtractor for aligned significands |
| `LeadingOne15_GRS` | Finds leading-one position and determines normalization shift, exponent adjustment (`Inc_or_Dec`), `ZERO`, and `STICKY_ONLY` |
| `step3` | Normalizes the significand, adjusts the 5-bit exponent via `ALU5`, and raises `overflow` / `underflow` flags |
| `ALU5` | 5-bit exponent increment/decrement unit with overflow detection |
| `step4` | **GRS rounding hardware** — produces `rounded_sig[14:0]` from `pre_round_sig[14:0]` and `normm_or_renormm` |

*(The `.circ` file also contains helper/unused subcircuits `ADD_SUB`, `main`, and empty `VAGUE_CONTROL`.)*

See `B1_Group6/Block_diagram_group6.pdf` for the complete block diagram.

## Sample Test Cases (`B1_Group6/testcases.pdf`)

| # | Test Case | Input A | Input B | Expected Result / Flag |
| :-: | :--- | :--- | :--- | :--- |
| 1 | Normal addition (`12.0 + 0.5`) | `0 10010 1000000000` | `0 01110 0000000000` | `0 10010 1001000000` (`12.5`) |
| 2 | Normalization (`15.0 + 1.0`) | `0 10010 1110000000` | `0 01111 0000000000` | `0 10011 0000000000` (`16.0`) |
| 3 | GRS rounding (`16.0 + 0.01171875`) | `0 10011 0000000000` | `0 01000 1000000000` | `0 10011 0000000001` |
| 4 | Overflow (`Max + Max`) | `0 11110 1111111111` | `0 11110 1111111111` | `OVERFLOW FLAG = ON` |
| 5 | Underflow (cancellation) | `0 01010 0000000001` | `1 01010 0000000000` | `UNDERFLOW FLAG = ON` |

## Repository Structure

```text
floating_point_adder_simulation/
├── B1_Group6/
│   ├── CSE210_Assignment2.pdf      # Assignment specification
│   ├── Block_diagram_group6.pdf    # System block diagram
│   ├── final_design_group6.circ    # Logisim-evolution v4.1.0 circuit
│   └── testcases.pdf               # Sample test cases and expected outputs
└── README.md
```

## How to Run

1. Install [Logisim-evolution v4.1.0](https://github.com/logisim-evolution/logisim-evolution) (or compatible 4.x release).
2. Open `B1_Group6/final_design_group6.circ`.
3. Select the **`step1`** subcircuit (top-level design).
4. Set the 16-bit inputs `A` and `B` using the **Poke Tool**, tick the clock inside `step1` to advance through the registered `control` stages, and inspect `sign_final`, `exp_final`, `fraction_final`, and the status flags.

## Course Info

- **Course:** CSE 210 — Computer Architecture Sessional (January 2026)
- **Institution:** Bangladesh University of Engineering and Technology (BUET)
- **Group:** Section B1, Group 6
