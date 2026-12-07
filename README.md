# Smart Fare Gate Controller for Namma Metro

**Subject:** Applied Digital Logic Circuit Design (ADLD) — Project-Based Learning (PBL)  
**Tool:** Logisim Evolution v5.0.0  
**Primary Deliverable:** [`Smart_Fare_Gate_Controller.circ`](Smart_Fare_Gate_Controller.circ)

## Overview

This project implements an intelligent, synchronous **Smart Fare Gate Controller** for Namma Metro in Logisim Evolution. The entire system is orchestrated by a central **4-bit Moore Finite State Machine (`Gate_FSM`)** that coordinates fare calculation, ROM lookup, single-deduction balance verification, IR-based passenger & tailgating detection, passenger counting, emergency override, and 7-segment decimal displays.

## Project Structure

```text
Smart_Fare_Gate_Controller/
├── Smart_Fare_Gate_Controller.circ
├── README.md
├── Documentation/
│   ├── Project_Report.md
│   ├── FSM_State_Table.md
│   ├── Test_Cases.md
│   ├── Architecture.md
│   ├── FSM_State_Diagram.png
│   └── Block_Diagram.png
└── Circuit_Screenshots/
    ├── Main_System.png
    ├── Gate_FSM.png
    ├── Fare_Verification.png
    └── Display_Controller.png
```

## How to Open and Demonstrate in Logisim Evolution

1. Open **Logisim Evolution (v5.0.0)** and load `Smart_Fare_Gate_Controller.circ`.
2. Ensure the top-level circuit **`Main_System`** is active (it is set as `<main>`).
3. **Reset the system:** Set `Reset = 1`, toggle `Clk` (or leave `Reset = 1` briefly), then set `Reset = 0`.
4. **Set Passenger Inputs (Top):**
   - `Source_Station` (4-bit, e.g., `0011` = Station 3)
   - `Destination_Station` (4-bit, e.g., `1000` = Station 8)
   - `Card_Balance` (8-bit, e.g., `01100100` = ₹100)
5. **Step the Clock (`Clk`):**
   - **Tick 1 (`IDLE` → `READ_INPUT`):** `Load_Input` latches `Fare` and `Card_Balance`.
   - **Tick 2 (`READ_INPUT` → `CHECK_PAYMENT`):** Comparator checks `Balance >= Fare` and valid journey (`1 <= Distance <= 10`).
   - **Tick 3 (`CHECK_PAYMENT` → `PAYMENT_APPROVED` or `DENIED`):** If valid, `Balance_Update_Enable = 1` and `Green_LED = 1`.
   - **Tick 4 (`PAYMENT_APPROVED` → `GATE_OPEN`):** Balance is deducted **once** (`100 - 50 = 50`); `Gate_Open = 1`.
6. **Simulate Passenger Passage (Side Inputs):**
   - Set `IR_Entry_Sensor = 1, IR_Exit_Sensor = 0` → step `Clk` (entering).
   - Set `IR_Entry_Sensor = 0, IR_Exit_Sensor = 1` → step `Clk` (crossing).
   - Set `IR_Entry_Sensor = 0, IR_Exit_Sensor = 0` → step `Clk` (`GATE_OPEN` → `PASSENGER_DETECTED`).
   - Step `Clk` → `GATE_CLOSE` (`Passenger_Count` increments by 1) → step `Clk` → `IDLE`.
7. **Test Emergency / Tailgating:**
   - Set `Emergency_Override = 1` and step `Clk` from any state → `EMERGENCY` (`Gate_Open = 1`, `Emergency_Out = 1`, no fare deducted).
   - While in `GATE_OPEN`, set `IR_Exit_Sensor = 1` before `IR_Entry_Sensor = 1` and step `Clk` → `ALARM` (`Alarm_Out = 1`, `Red_LED_Out = 1`).
