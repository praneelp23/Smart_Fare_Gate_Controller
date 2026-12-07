# Test Plan & Verified Simulation Results

All tests were executed directly against [`Smart_Fare_Gate_Controller.circ`](../Smart_Fare_Gate_Controller.circ) using **Logisim Evolution v5.0.0** CLI test-vector runner (`java -jar logisim-evolution-5.0.0-all.jar -w <circuit> <vector_file> Smart_Fare_Gate_Controller.circ`).

## Summary of Automated Runs

| Circuit Tested | Vectors Run | Passed | Failed | Status |
|---|---|---|---|---|
| `Distance_Calculator` | 6 | 6 | 0 | PASS |
| `Fare_ROM` | 13 | 13 | 0 | PASS |
| `Gate_FSM` | 15 | 15 | 0 | PASS |
| `Sensor_Controller` | 10 | 10 | 0 | PASS |
| `Passenger_Counter` | 10 | 10 | 0 | PASS |
| `Display_Controller` | 3 | 3 | 0 | PASS |
| `Main_System` (All 10 Scenarios) | 115 | 115 | 0 | PASS |

## Detailed System Test Cases (`Main_System`)

| # | Scenario | Inputs | Expected Result | Observed Result (Logisim v5.0.0) |
|---|---|---|---|---|
| 1 | Valid Journey | `Source=3`, `Dest=8`, `Balance=100` | Distance 5, Fare ₹50, Balance ₹50, Gate opens (`Gate_Open_Out=1`, `Green_LED_Out=1`) | `Fare_Out=0x32` (50), `Balance_Out=0x32` (50), `FSM_State_Out=0x5` (`GATE_OPEN`), `Gate_Open_Out=1` — **PASS** |
| 2 | Insufficient Balance | `Source=3`, `Dest=8`, `Balance=30` | Fare ₹50, Gate denied (`Red_LED_Out=1`), Balance unchanged (₹30) | `Fare_Out=0x32` (50), `Balance_Out=0x1e` (30), `FSM_State_Out=0x4` (`DENIED`), `Gate_Open_Out=0`, `Red_LED_Out=1` — **PASS** |
| 3 | Reverse Direction | `Source=8`, `Dest=3`, `Balance=100` | Distance 5, Fare ₹50, Balance ₹50, Gate opens | `Fare_Out=0x32` (50), `Balance_Out=0x32` (50), `FSM_State_Out=0x5`, `Gate_Open_Out=1` — **PASS** |
| 4 | Same Source & Destination | `Source=3`, `Dest=3`, `Balance=100` | Invalid journey, gate stays closed (`DENIED`), no deduction | `Fare_Out=0x00`, `Balance_Out=0x64` (100), `FSM_State_Out=0x4` (`DENIED`), `Gate_Open_Out=0`, `Red_LED_Out=1` — **PASS** |
| 5 | Emergency Override | `Emergency_Override=1` | Gate opens (`Gate_Open_Out=1`, `Emergency_Out=1`) without fare deduction | `FSM_State_Out=0x9` (`EMERGENCY`), `Fare_Out=0x00`, `Balance_Out=0x00`, `Gate_Open_Out=1`, `Emergency_Out=1` — **PASS** |
| 6 | Valid Sensor Sequence | In `GATE_OPEN`: `(1,0)` → `(0,1)` → `(0,0)` | `GATE_OPEN` → `PASSENGER_DETECTED` → `GATE_CLOSE` → `IDLE`; Counter = 1 | `FSM_State_Out`: `5 → 6 → 7 → 0`, `Passenger_Count=0x01` — **PASS** |
| 7 | Invalid Sensor Sequence | In `GATE_OPEN`: `IR_Exit=1` before `IR_Entry=1` | Transitions to `ALARM`, `Alarm_Out=1`, `Red_LED_Out=1`, `Gate_Open_Out=0` | `FSM_State_Out=0x8` (`ALARM`), `Alarm_Out=1`, `Red_LED_Out=1`, `Gate_Open_Out=0` — **PASS** |
| 8 | Multiple Passengers | 3 completed valid journeys sequentially | `Passenger_Count` increments once per journey to `3` | `Passenger_Count` progressed `0x00 → 0x01 → 0x02 → 0x03` — **PASS** |
| 9 | Repeated Clock Cycles | Extra clock cycles while in `GATE_OPEN` | Balance remains ₹50 (never deducted more than once) | `Balance_Out` remained `0x32` (50) across all repeated cycles — **PASS** |
| 10 | Reset | Assert `Reset=1` from `ALARM` state | Immediate return to `IDLE (0x0)`, `Alarm_Out=0`, `Gate_Open_Out=0`, `Passenger_Count=0` | `FSM_State_Out=0x0`, `Alarm_Out=0`, `Gate_Open_Out=0`, `Passenger_Count=0x00` — **PASS** |
