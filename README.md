# Implementation-of-Testbench-Components-with-Functional-Coverage


## Objective
To implement a modular, class-based SystemVerilog testbench for a 4-bit synchronous up/down counter and verify its functionality using functional coverage.

## Design Under Test (DUT)
A 4-bit up/down counter with the following control signals:
- `clk`: Clock
- `reset`: Synchronous reset
- `valid`: Transaction validity
- `en`: Counter enable
- `up_down`: Counting direction
- `count`: 4-bit counter output

## Testbench Architecture

The testbench consists of the following components:

1. Transaction – Holds randomized stimulus.
2. Generator – Generates randomized transactions.
3. Driver – Drives stimulus to the DUT.
4. Monitor – Observes DUT responses.
5. Scoreboard – Compares expected and actual outputs.
6. Environment – Instantiates and connects all components.

Mailboxes are used for communication, and an event is used for synchronization.

## Functional Coverage

The coverage model includes:
- Enable and disable conditions.
- Up-counting and down-counting directions.
- Cross coverage of enable and direction.
- Zero and maximum counter values.
- Middle counter values.
- Up-counting wraparound (15 → 0).
- Down-counting wraparound (0 → 15).

## Test Configuration
- Number of randomized transactions: 100
- Testbench methodology: Class-based SystemVerilog
- Verification approach: Functional simulation and scoreboard checking.

## Learning Outcomes
- Understanding modular testbench architecture.
- Using classes and randomization.
- Implementing mailbox-based communication.
- Developing a reference scoreboard.
- Creating functional coverage models.
