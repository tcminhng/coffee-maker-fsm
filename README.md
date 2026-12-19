# Coffee Maker FSM

A synchronous digital logic controller for an automated coffee maker, developed as an EEE 120 Digital Design Fundamentals capstone at Arizona State University.

The design uses a seven-state finite-state machine (FSM) to sequence drink preparation and cleanup. It is implemented as a gate-level circuit in [Digital](https://github.com/hneemann/Digital).

## Circuit schematic

![Gate-level coffee maker FSM circuit](images/coffee-maker-circuit-final.webp)

*Gate-level implementation in Digital, showing the next-state logic, three D flip-flops, state feedback, indicator LEDs, and seven-segment state display.*

## Features

- Three drink selections: plain coffee, milk coffee, and flavored foamy coffee.
- Three-bit state register implemented with three D flip-flops and asynchronous reset.
- Combinational next-state and output logic derived using Karnaugh maps.
- Green idle and red busy indicators, plus a seven-segment state display.
- Cleanup interlock that prevents another cycle until the drink selector returns to `00`.

## Architecture

```mermaid
flowchart LR
    SEL["Drink selector (G1, G0)"] --> NS["Combinational next-state logic"]
    NS --> FF["3-bit D flip-flop register"]
    CLK["Clock"] --> FF
    RST["Reset"] --> FF
    FF --> NS
    FF --> OUT["Output logic"]
    OUT --> LED["Idle and busy LEDs"]
    OUT --> DISP["State display"]
```

### State flow

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> HEAT: Drink selected
    HEAT --> SHOT
    SHOT --> CLEAN: Plain coffee
    SHOT --> ADD_MILK: Milk or flavored coffee
    ADD_MILK --> CLEAN: Milk coffee
    ADD_MILK --> ADD_SYRUP: Flavored coffee
    ADD_SYRUP --> FROTH
    FROTH --> CLEAN
    CLEAN --> IDLE: Selector 00
```

### State definitions

| Encoding | State | Function |
| --- | --- | --- |
| 000 | IDLE | Wait for a selection |
| 001 | HEAT | Heat water |
| 010 | SHOT | Prepare a coffee shot |
| 011 | ADD_MILK | Add milk |
| 100 | ADD_SYRUP | Add syrup |
| 101 | FROTH | Froth the beverage |
| 110 | CLEAN | Complete cleanup and wait for selector release |

### Drink sequences

| Selector | Sequence after IDLE |
| --- | --- |
| `01` | HEAT → SHOT → CLEAN |
| `10` | HEAT → SHOT → ADD_MILK → CLEAN |
| `11` | HEAT → SHOT → ADD_MILK → ADD_SYRUP → FROTH → CLEAN |

Returning the selector to `00` during CLEAN allows the controller to return to IDLE. The unused state encoding `111` is designed to recover to IDLE.

## Running the circuit

1. Install and open the Digital logic simulator.
2. Open [`coffee_maker_design_1.dig`](coffee_maker_design_1.dig).
3. Start simulation and pulse the reset input to initialize the state.
4. Choose a drink using inputs `G1` and `G0`.
5. Toggle `clk` to advance the state machine, observing the numeric state and LEDs.
6. Return the selector to `00` once CLEAN is reached.

## Verification checklist

- Reset initializes the controller to IDLE.
- Each selection follows its intended sequence in the table above.
- The green LED indicates IDLE; the red LED indicates a non-idle state.
- Holding a nonzero selection in CLEAN does not trigger a new drink.
- Releasing the selector allows the next preparation cycle.

This checklist describes expected behavior for reproducing the simulation; it is not a claim of automated test coverage.

## Skills demonstrated

Finite-state machine design, synchronous sequential logic, Boolean algebra, Karnaugh-map minimization, digital circuit simulation, D flip-flops, and hardware control logic.

## Repository contents

- `coffee_maker_design_1.dig` — editable gate-level circuit for the coffee maker controller.
- `images/coffee-maker-circuit-final.webp` — gate-level schematic screenshot.
- `README.md` — architecture, operation, and verification instructions.

This project is a digital simulation, not a physical appliance controller. Course handouts and personal information from the original report are not included.
