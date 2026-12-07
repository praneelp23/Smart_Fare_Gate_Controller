# How the Smart Fare Gate Controller Works (Complete Guide)

This guide explains the exact hardware operation of the **Smart Fare Gate Controller for Namma Metro**, focusing on how the **Central Moore FSM (`Gate_FSM`)** coordinates every module from card tap to gate close.

---

## 1. Big Picture: Why the FSM Controls Everything

In a real metro fare gate, you cannot let the balance subtractor or passenger counter run freely on every clock tick—if you did, a passenger standing at the gate for 5 clock cycles would be charged 5 times and counted 5 times.

To prevent this, **no datapath register or counter is allowed to update on its own**. Instead, the central synchronous Moore Finite State Machine (**`Gate_FSM`**) acts as the conductor of an orchestra:
- It enables **`Load_Input`** for **1 clock cycle** to snapshot the card balance and fare.
- It enables **`Balance_Update_Enable`** for **1 clock cycle** to deduct the fare.
- It enables **`Gate_Open`** only after payment is approved (or during an emergency).
- It enables **`Counter_Enable`** for **1 clock cycle** only after the IR sensors confirm one passenger has walked through.

Because **`Gate_FSM` is a Moore machine**, every control output depends **only on the current 4-bit state** (`State_Reg`), never directly on noisy input switches. This guarantees clean, glitch-free control signals.

---

## 2. Step-by-Step Walkthrough of `Gate_FSM`

The FSM uses a **4-bit State Register (`State_Reg`)** with 10 active states (`0000` to `1001`) and safe recovery (`→ IDLE`) for unused codes `1010`–`1111`.

### State 0 — `IDLE` (`0000`)
- **What happens:** The gate is closed and waiting for a transaction. All control outputs (`Load_Input`, `Balance_Update_Enable`, `Gate_Open`, `Counter_Enable`, `Alarm`, `Emergency_Indicator`) are `0`.
- **Next state:** On the next rising clock edge, the FSM moves to `READ_INPUT` (`0001`).

### State 1 — `READ_INPUT` (`0001`)
- **What happens:** `Gate_FSM` sets **`Load_Input = 1`**.
- **Inside `Fare_Verification`:**
  - `Fare_Reg` is enabled by `Load_Input` and latches the 8-bit `Fare` from `Fare_ROM`.
  - `Balance_Reg` is enabled by `Load_Input | Balance_Update_Enable` and its input Mux (`sel = Balance_Update_Enable = 0`) selects `Card_Balance` from the top-level switch.
  - On the rising clock edge leaving `READ_INPUT`, both `Fare_Reg` and `Balance_Reg` capture the passenger's journey fare and initial card balance.
- **Next state:** Unconditionally moves to `CHECK_PAYMENT` (`0010`).

### State 2 — `CHECK_PAYMENT` (`0010`)
- **What happens:** `Load_Input` returns to `0`, so `Fare_Reg` and `Balance_Reg` are now locked for the rest of the transaction.
- **Payment check:** An 8-bit unsigned comparator checks `Balance_Reg >= Fare_Reg`, and `Distance_Calculator` provides `Invalid_Journey` (`1` if `Distance == 0` or `Distance > 10`).
  - `Payment_Valid = (Balance_Reg >= Fare_Reg) AND (NOT Invalid_Journey)`
- **Next state:**
  - If `Payment_Valid == 1` → **`PAYMENT_APPROVED` (`0011`)**
  - If `Payment_Valid == 0` → **`DENIED` (`0100`)**

### State 3 — `PAYMENT_APPROVED` (`0011`) — *How Fare Deduction Works*
- **What happens:** `Gate_FSM` sets **`Balance_Update_Enable = 1`** and **`Green_LED = 1`**.
- **Exact deduction mechanism:**
  - Inside `Fare_Verification`, an 8-bit subtractor continuously computes `New_Balance = Balance_Reg - Fare_Reg`.
  - When `Balance_Update_Enable == 1`, the 2:1 Mux in front of `Balance_Reg` switches from `Card_Balance` (`0`) to `New_Balance` (`1`), and `Balance_Reg`'s enable (`Load_Input | Balance_Update_Enable`) becomes `1`.
  - At the **single rising clock edge** that transitions `PAYMENT_APPROVED → GATE_OPEN`, `Balance_Reg` overwrites its old balance with `New_Balance`!
- **Why double-deduction is impossible:** As soon as that single clock edge occurs, the FSM enters `GATE_OPEN`, where `Balance_Update_Enable` drops back to `0`. Even if the clock ticks 100 more times while the gate is open, `Balance_Reg` holds its updated balance unchanged.

### State 4 — `DENIED` (`0100`)
- **What happens:** `Red_LED = 1`, `Gate_Close = 1`, `Gate_Open = 0`, `Balance_Update_Enable = 0`. The balance is untouched and the gate stays shut.
- **Next state:** Returns to `IDLE` (`0000`) on the next clock edge.

### State 5 — `GATE_OPEN` (`0101`) — *Waiting for the Passenger*
- **What happens:** `Gate_Open = 1`, `Green_LED = 1`. The physical barrier opens and `Sensor_Controller` is enabled (because `Sensor_Controller` resets whenever `Gate_Open == 0`).
- **Next state (3 possibilities):**
  1. **`Sensor_Error == 1`** (tailgating or reverse entry) → **`ALARM` (`1000`)**
  2. **`Passenger_Passed == 1`** (valid `IR_ENTRY → IR_EXIT → 00` sequence) → **`PASSENGER_DETECTED` (`0110`)**
  3. **Otherwise** → stays in **`GATE_OPEN` (`0101`)** until the passenger passes or an error occurs.

### State 6 — `PASSENGER_DETECTED` (`0110`) — *How Passenger Counting Works*
- **What happens:** `Gate_FSM` sets **`Counter_Enable = 1`** for **1 clock cycle** (while keeping `Gate_Open = 1`, `Green_LED = 1`).
- **Exact counting mechanism:** `Passenger_Counter` is an 8-bit register fed by an 8-bit `+1` adder (`Pax_Reg + 1`). Its write-enable is connected directly to `Counter_Enable`. On the rising clock edge leaving `PASSENGER_DETECTED`, `Pax_Reg` increments by **exactly 1**.
- **Next state:** Unconditionally moves to **`GATE_CLOSE` (`0111`)**.

### State 7 — `GATE_CLOSE` (`0111`)
- **What happens:** `Counter_Enable` drops to `0`, `Gate_Open` drops to `0`, and `Gate_Close = 1`. The barrier closes (and `Sensor_Controller` resets to its idle state).
- **Next state:** Returns to **`IDLE` (`0000`)** for the next passenger.

### State 8 — `ALARM` (`1000`)
- **What happens:** Triggered when `Sensor_Controller` detects a violation while the gate is open. `Alarm = 1`, `Red_LED = 1`, `Gate_Close = 1`, `Gate_Open = 0`.
- **Next state:** Latches in `ALARM` until **`Reset = 1`** (or `Emergency_Override = 1`).

### State 9 — `EMERGENCY` (`1001`) — *Priority Override*
- **What happens:** At the end of `Gate_FSM`'s next-state logic, a 2:1 Mux controlled by `Emergency_Override` overrides *every* normal transition: if `Emergency_Override == 1`, the next state is **always `EMERGENCY` (`1001`)**.
- **Outputs:** `Gate_Open = 1`, `Green_LED = 1`, `Emergency_Indicator = 1`. Crucially, `Balance_Update_Enable = 0` and `Counter_Enable = 0`, so passengers evacuate safely without any fare deduction.
- **Next state:** When `Emergency_Override` returns to `0`, the FSM returns to `IDLE` (`0000`).

---

## 3. How Supporting Modules Work

### A. Distance Calculator (`Distance_Calculator`)
Metro travel is bidirectional (Station 3 → 8 and Station 8 → 3 must cost the same).
1. A 4-bit unsigned **Comparator** checks if `Source < Destination` (`lt`) and `Source == Destination` (`eq`).
2. Two 4-bit **Subtractors** compute `Source - Destination` and `Destination - Source`.
3. A **2:1 Multiplexer** controlled by `lt` selects `Destination - Source` when `Source < Destination`, and `Source - Destination` otherwise—producing `|Source - Destination|`.
4. A second **Comparator** checks `Distance > 10` (`gt`). If `eq == 1` (same station) or `gt == 1` (out of range), **`Invalid_Journey = 1`**.

### B. Fare Lookup (`Fare_ROM`)
A **16×8 ROM** uses the 4-bit `Distance` as its address:
- Address `1`–`10` → `₹10` (`0x0A`) to `₹100` (`0x64`) in steps of `₹10`.
- Address `0` and `11`–`15` → `₹0` (`0x00`).

### C. IR Sensor & Tailgating Controller (`Sensor_Controller`)
Uses a dedicated **2-bit state register** (`00` = Idle, `01` = Entering, `10` = Crossing, `11` = Alarm) that stays reset whenever `Gate_Open == 0`:
- **Valid passage:** `00` → sees `IR_ENTRY=1, IR_EXIT=0` → `01` → sees `IR_EXIT=1` → `10` → sees both `0, 0` → pulses **`Passenger_Passed = 1`**.
- **Reverse entry:** In `00`, if `IR_EXIT=1` is triggered before `IR_ENTRY=1` → jumps to `11` (**`Sensor_Error = 1`**).
- **Tailgating:** In `10` (first passenger still in exit beam), if `IR_ENTRY=1, IR_EXIT=0` triggers again (second person sneaking in) → jumps to `11` (**`Sensor_Error = 1`**).

### D. 7-Segment Display Controller (`Display_Controller` & `BCD_to_7Seg`)
Converts 8-bit binary `Latched_Fare` and `Current_Balance` (`0`–`255`) into 3 decimal digits each:
1. **Divider 1 (`/ 100`):** Quotient = Hundreds digit; Remainder (`Rem100`) goes to Divider 2.
2. **Divider 2 (`Rem100 / 10`):** Quotient = Tens digit; Remainder = Ones digit.
3. Each 4-bit BCD digit is decoded by **`BCD_to_7Seg`** (a 16×7 ROM storing active-high segment patterns `a`–`g`) to drive the six `7-Segment Display` units on `Main_System`.
