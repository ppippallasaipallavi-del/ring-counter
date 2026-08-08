# 4-bit Ring Counter using Verilog

## Overview

This project implements and simulates a **4-bit Ring Counter** using Verilog HDL.

A ring counter is a type of shift register in which the output of the last flip-flop is connected back to the input of the first flip-flop.

In this project, a single `1` continuously rotates through the four flip-flops.

The counting sequence is:

```text
0001 → 0010 → 0100 → 1000 → 0001
```

## Features

* 4-bit ring counter
* Synchronous counting with clock
* Asynchronous reset
* One-hot output sequence
* Verilog HDL implementation
* Testbench verification
* GTKWave simulation

## Block Diagram

```text
                 ┌─────────┐
        ┌───────►│   FF0   │────► Q0
        │        └─────────┘
        │
        │        ┌─────────┐
        └────────│   FF3   │◄──── Q3
                 └─────────┘

        Q0 → Q1 → Q2 → Q3 → Q0
```

## Ring Counter Sequence

```text
Initial : 0001

Clock 1 : 0010
Clock 2 : 0100
Clock 3 : 1000
Clock 4 : 0001
Clock 5 : 0010
```

The `1` rotates through the four output positions.

## Truth Table / State Sequence

| Clock | Q3 | Q2 | Q1 | Q0 |
| ----: | -- | -- | -- | -- |
| Reset | 0  | 0  | 0  | 1  |
|     1 | 0  | 0  | 1  | 0  |
|     2 | 0  | 1  | 0  | 0  |
|     3 | 1  | 0  | 0  | 0  |
|     4 | 0  | 0  | 0  | 1  |

## Inputs and Outputs

### Inputs

* `CLK` – Clock signal
* `RESET` – Reset signal

### Output

* `Q[3:0]` – 4-bit ring counter output

## Operation

When `RESET` is HIGH, the counter is initialized to:

```text
0001
```

When `RESET` becomes LOW, the counter starts rotating the `1` on every rising edge of the clock.

The sequence is:

```text
0001 → 0010 → 0100 → 1000 → 0001
```

## Project Structure

```text
ring-counter-verilog/
│
├── README.md
├── ring_counter_4bit.v
├── tb_ring_counter_4bit.v
└── simulation/
    └── waveform.vcd
```

## Files

### `ring_counter_4bit.v`

Contains the Verilog implementation of the 4-bit Ring Counter.

### `tb_ring_counter_4bit.v`

Contains the testbench used to verify the counter sequence.

### `simulation/waveform.vcd`

Contains the waveform generated during simulation.

## Simulation

This project can be simulated using **Icarus Verilog** and **GTKWave**.

### Step 1: Compile

```bash
iverilog -o ring_sim ring_counter_4bit.v tb_ring_counter_4bit.v
```

### Step 2: Run

```bash
vvp ring_sim
```

The testbench generates:

```text
waveform.vcd
```

### Step 3: View Waveform

```bash
gtkwave waveform.vcd
```

Add these signals in GTKWave:

```text
CLK
RESET
Q
```

## Expected Output

After reset:

```text
Q = 0001
```

Then the counter rotates:

```text
Q = 0010
Q = 0100
Q = 1000
Q = 0001
```

This sequence repeats continuously.

## Applications

Ring counters are used in:

* Sequence generators
* Timing circuits
* Digital control systems
* Frequency division
* LED chaser circuits
* State-machine applications
* FPGA and digital logic designs

## Advantages

* Simple circuit design
* Easy to decode
* Produces one-hot outputs
* Useful for timing and sequencing
* Easy to implement using flip-flops

## Tools Used

* Verilog HDL
* Icarus Verilog
* GTKWave
* GitHub

## Conclusion

A 4-bit Ring Counter was successfully designed using Verilog HDL. The testbench verifies the rotating one-hot sequence, and the simulation waveform demonstrates the correct operation of the counter.

## Author

**Shahanaj**
