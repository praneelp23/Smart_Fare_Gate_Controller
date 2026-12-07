# Gate FSM State Encoding & Transition Table

![FSM State Diagram](FSM_State_Diagram.png)

## 1. State Encoding (4-bit Moore FSM)

| State Name | Binary (`S3..S0`) | Hex / Dec | Description |
|---|---|---|---|
| `IDLE` | `0000` | `0x0` (0) | Waiting for next transaction; all actuators idle. |
| `READ_INPUT` | `0001` | `0x1` (1) | Latches `Fare` and `Card_Balance` into transaction registers (`Load_Input = 1`). |
| `CHECK_PAYMENT` | `0010` | `0x2` (2) | Evaluates `Payment_Valid = (Balance >= Fare) && !Invalid_Journey`. |
| `PAYMENT_APPROVED` | `0011` | `0x3` (3) | Triggers single-cycle balance deduction (`Balance_Update_Enable = 1`). |
| `DENIED` | `0100` | `0x4` (4) | Insufficient balance or invalid journey; gate remains closed, `Red_LED = 1`. |
| `GATE_OPEN` | `0101` | `0x5` (5) | Gate opens (`Gate_Open = 1`, `Green_LED = 1`); waits for IR sensor sequence. |
| `PASSENGER_DETECTED` | `0110` | `0x6` (6) | Valid passage completed; increments `Passenger_Counter` once (`Counter_Enable = 1`). |
| `GATE_CLOSE` | `0111` | `0x7` (7) | Closes gate (`Gate_Close = 1`) and returns to `IDLE`. |
| `ALARM` | `1000` | `0x8` (8) | Reverse entry or tailgating detected; holds `Alarm = 1, Red_LED = 1` until `Reset`. |
| `EMERGENCY` | `1001` | `0x9` (9) | Synchronous override from any state (`Emergency = 1`); opens gate without fare deduction. |
| Unused (`1010`–`1111`) | `1010`–`1111` | `0xA`–`0xF` | Safe recovery: all outputs safe, next state unconditionally `IDLE` (`0000`). |

## 2. State Transition Table

*Note: Asynchronous `Reset = 1` forces `IDLE (0000)` immediately. Synchronous `Emergency = 1` has highest priority from any state and transitions to `EMERGENCY (1001)` without asserting `Balance_Update_Enable`.*

| Current State | Condition (`Emergency = 0`) | Next State |
|---|---|---|
| `IDLE (0000)` | Unconditional | `READ_INPUT (0001)` |
| `READ_INPUT (0001)` | Unconditional | `CHECK_PAYMENT (0010)` |
| `CHECK_PAYMENT (0010)` | `Payment_Valid = 1` | `PAYMENT_APPROVED (0011)` |
| `CHECK_PAYMENT (0010)` | `Payment_Valid = 0` | `DENIED (0100)` |
| `PAYMENT_APPROVED (0011)` | Unconditional | `GATE_OPEN (0101)` |
| `DENIED (0100)` | Unconditional | `IDLE (0000)` |
| `GATE_OPEN (0101)` | `Sensor_Error = 1` | `ALARM (1000)` |
| `GATE_OPEN (0101)` | `Sensor_Error = 0` & `Passenger_Passed = 1` | `PASSENGER_DETECTED (0110)` |
| `GATE_OPEN (0101)` | `Sensor_Error = 0` & `Passenger_Passed = 0` | `GATE_OPEN (0101)` |
| `PASSENGER_DETECTED (0110)` | Unconditional | `GATE_CLOSE (0111)` |
| `GATE_CLOSE (0111)` | Unconditional | `IDLE (0000)` |
| `ALARM (1000)` | Unconditional (holds until `Reset`) | `ALARM (1000)` |
| `EMERGENCY (1001)` | `Emergency = 0` | `IDLE (0000)` |
| Any State (`0000`–`1111`) | `Emergency = 1` | `EMERGENCY (1001)` |
| Invalid (`1010`–`1111`) | `Emergency = 0` | `IDLE (0000)` |

## 3. Moore Output Table

| State | `Load_Input` | `Balance_Update_Enable` | `Gate_Open` | `Gate_Close` | `Counter_Enable` | `Green_LED` | `Red_LED` | `Alarm` | `Emergency_Indicator` |
|---|---|---|---|---|---|---|---|---|---|
| `IDLE (0000)` | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `READ_INPUT (0001)` | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `CHECK_PAYMENT (0010)` | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `PAYMENT_APPROVED (0011)` | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| `DENIED (0100)` | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 |
| `GATE_OPEN (0101)` | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| `PASSENGER_DETECTED (0110)` | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 0 |
| `GATE_CLOSE (0111)` | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| `ALARM (1000)` | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 0 |
| `EMERGENCY (1001)` | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 1 |
