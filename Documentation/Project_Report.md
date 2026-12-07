

# Smart Fare Gate Controller for Namma Metro — Project Report

**Course:** Applied Digital Logic Circuit Design (ADLD)  
**Project Type:** Project-Based Learning (PBL)  
**Simulation Environment:** Logisim Evolution v5.0.0

---

## 1. Problem Statement & Objectives

Automated fare collection (AFC) gates in metro stations such as Namma Metro must compute journey fares accurately, verify smart-card balances without double-deduction, enforce single-passenger entry using IR sensors, detect tailgating or reverse entry, count valid passengers, and support emergency evacuation overrides.

The objective of this project is to design, implement, and verify a complete synchronous digital hardware controller in Logisim Evolution centered around a **4-bit Moore Finite State Machine (`Gate_FSM`)**.

## 2. System Architecture

The system is partitioned into 8 hierarchical subcircuits integrated in `Main_System`:
1. **`Distance_Calculator`**: Computes `|Source - Destination|` bidirectionally using a 4-bit unsigned Comparator, two 4-bit Subtractors, and a 2:1 Multiplexer. Flags `Invalid_Journey` when `Distance == 0` or `Distance > 10`.
2. **`Fare_ROM`**: A 16×8 ROM storing fares for 1–10 stops (`₹10` to `₹100`) and `0` for invalid distances.
3. **`Fare_Verification`**: Latches `Fare` and `Card_Balance` during `READ_INPUT`, compares `Balance >= Fare`, and deducts `Fare` **exactly once** during `PAYMENT_APPROVED`.
4. **`Gate_FSM`**: Central 4-bit Moore FSM (10 active states + safe recovery for unused states `1010`–`1111`).
5. **`Sensor_Controller`**: 2-bit sequential IR sequence controller verifying `IR_ENTRY` → `IR_EXIT` → clear (`00`) and raising `Sensor_Error` on reverse entry or tailgating.
6. **`Passenger_Counter`**: 8-bit synchronous up-counter (`Register` + `Adder`) incremented once in `PASSENGER_DETECTED`.
7. **`Display_Controller` & `BCD_to_7Seg`**: Converts 8-bit binary Fare and Balance into Hundreds, Tens, and Ones BCD digits via `/100` and `/10` dividers and decodes them to six `7-Segment Display` units.

![System Block Diagram](Block_Diagram.png)

## 3. Central Moore FSM Design

The `Gate_FSM` uses a 4-bit `State_Reg`, a 4-to-16 `Decoder`, combinational `OR` gates for Moore outputs, a 16:1 4-bit `Multiplexer` for normal next-state selection, and a 2:1 `Multiplexer` giving `Emergency` synchronous priority over all states.

![FSM State Diagram](FSM_State_Diagram.png)

For full state encoding, transition conditions, and Moore output tables, see [FSM_State_Table.md](FSM_State_Table.md).

## 4. Circuit Implementation Screenshots

### Top-Level (`Main_System`)
![Main_System](../Circuit_Screenshots/Main_System.png)

### Central Controller (`Gate_FSM`)
![Gate_FSM](../Circuit_Screenshots/Gate_FSM.png)

### Fare Verification (`Fare_Verification`)
![Fare_Verification](../Circuit_Screenshots/Fare_Verification.png)

### Display Controller (`Display_Controller`)
![Display_Controller](../Circuit_Screenshots/Display_Controller.png)

## 5. Verification & Results

All subcircuits and the integrated `Main_System` were simulated using Logisim Evolution v5.0.0's `--test-vector` engine across 115 sequential vectors covering all 10 required scenarios (valid journey, insufficient balance, reverse direction, same source/destination, emergency override, valid IR passage, invalid IR alarm, 3-passenger count, repeated clock cycles, and reset). Every test passed with **0 failures**. See [Test_Cases.md](Test_Cases.md) for the complete test log.

## 6. Conclusion

The Smart Fare Gate Controller demonstrates how a central synchronous Moore FSM cleanly coordinates datapath arithmetic, ROM lookup, single-cycle register updates, sensor sequence verification, and 7-segment display logic in a modular, faculty-demonstrable Logisim Evolution project.
