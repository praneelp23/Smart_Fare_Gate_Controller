# System Architecture

![System Block Diagram](Block_Diagram.png)

## Hierarchical Subcircuits

The Logisim Evolution project (`Smart_Fare_Gate_Controller.circ`) is organized into 8 modular subcircuits integrated inside `Main_System`:

| Subcircuit | Inputs | Outputs | Role |
|---|---|---|---|
| `Distance_Calculator` | `Source[3:0]`, `Destination[3:0]` | `Distance[3:0]`, `Invalid_Journey` | Computes `\|Source - Destination\|` using a 4-bit unsigned Comparator, two 4-bit Subtractors, and a 2:1 Mux. Flags `Invalid_Journey = 1` when `Distance == 0` or `Distance > 10`. |
| `Fare_ROM` | `Distance[3:0]` | `Fare[7:0]` | 16x8 ROM mapping 1–10 stops to ₹10–₹100 (`0x0a`–`0x64`), and 0 or 11–15 to `0x00`. |
| `Fare_Verification` | `Card_Balance[7:0]`, `Fare[7:0]`, `Invalid_Journey`, `Load_Input`, `Balance_Update_Enable`, `Clk`, `Reset` | `Payment_Valid`, `Payment_Denied`, `Current_Balance[7:0]`, `Latched_Fare[7:0]` | Latches `Fare` and `Card_Balance` during `READ_INPUT` (`Load_Input=1`), checks `Current_Balance >= Latched_Fare && !Invalid_Journey`, and updates `Balance_Reg` with `Current_Balance - Latched_Fare` only during `PAYMENT_APPROVED` (`Balance_Update_Enable=1`). |
| `Gate_FSM` | `Payment_Valid`, `Passenger_Passed`, `Sensor_Error`, `Emergency`, `Clk`, `Reset` | `State_Out[3:0]`, `Balance_Update_Enable`, `Load_Input`, `Gate_Open`, `Gate_Close`, `Counter_Enable`, `Green_LED`, `Red_LED`, `Alarm`, `Emergency_Indicator` | Central 4-bit Moore FSM controlling all modules. |
| `Sensor_Controller` | `IR_ENTRY`, `IR_EXIT`, `Gate_Open`, `Clk`, `Reset` | `Passenger_Passed`, `Sensor_Error` | 2-bit sequential detector verifying `IR_ENTRY` → `IR_EXIT` → clear (`00`) sequence while `Gate_Open=1`, and flagging reverse entry or tailgating as `Sensor_Error`. |
| `Passenger_Counter` | `Enable`, `Clk`, `Reset` | `Count[7:0]` | 8-bit synchronous up-counter (`Register` + `Adder(+1)`) enabled only during `PASSENGER_DETECTED` (1 clock cycle per valid passage). |
| `BCD_to_7Seg` | `BCD[3:0]` | `Seg[6:0]` | 16x7 ROM decoding BCD digits `0`–`9` to common-cathode 7-segment signals (`a`–`g`). |
| `Display_Controller` | `Fare[7:0]`, `Balance[7:0]` | `F_H_Seg[6:0]`, `F_T_Seg[6:0]`, `F_O_Seg[6:0]`, `B_H_Seg[6:0]`, `B_T_Seg[6:0]`, `B_O_Seg[6:0]` | Divides 8-bit binary values by `100` and `10` to extract Hundreds, Tens, and Ones BCD digits and drives six `7-Segment Display` units on `Main_System`. |

## Top-Level Layout (`Main_System`)

- **Top:** `Source_Station[3:0]`, `Destination_Station[3:0]`, `Card_Balance[7:0]`
- **Middle:** `Distance_Calculator` → `Fare_ROM` → `Fare_Verification`
- **Center:** Prominent `Gate_FSM` flanked by `Sensor_Controller` (left) and `Passenger_Counter` (right)
- **Side Inputs:** `Emergency_Override`, `IR_Entry_Sensor`, `IR_Exit_Sensor`, `Clk`, `Reset`
- **Bottom & Right Outputs:** 3-digit Fare 7-segment display, 3-digit Balance 7-segment display, `FSM_State_Out`, `Fare_Out`, `Balance_Out`, `Passenger_Count`, and status LEDs (`Gate_Open_Out`, `Green_LED_Out`, `Red_LED_Out`, `Alarm_Out`, `Emergency_Out`).
