# PHAN 5: THUC HANH & VI DU

## 1. BAI TAP CO BAN - DIEU KHIEN MOTOR

### Yeu cau:
- Start/Stop motor
- Emergency stop
- Indication lights

### I/O Assignment:
```
Inputs:
- I0.0: Start Button (NO)
- I0.1: Stop Button (NC)  
- I0.2: Emergency Stop (NC)

Outputs:
- Q0.0: Motor Contactor
- Q0.1: Running Light (Green)
- Q0.2: Stopped Light (Red)
```

### Ladder Logic:
```
Network 1: Motor Control
    |---| |---|/|---|/|---( )---|
    | Start | Stop | E-Stop| Motor |
    +-------+------+-------+-------+

Network 2: Running Light
    |---| |---( )---|
    | Motor | Green |
    +-------+------+

Network 3: Stopped Light  
    |---|/|---( )---|
    | Motor | Red  |
    +-------+------+
```

### Structured Text:
```
IF I_Start_Button AND NOT I_Stop_Button AND NOT I_Emergency_Stop THEN
    Q_Motor := TRUE;
ELSE
    Q_Motor := FALSE;
END_IF

Q_Green_Light := Q_Motor;
Q_Red_Light := NOT Q_Motor;
```

## 2. BAI TAP TIMER - CONVEYOR CONTROL

### Yeu cau:
- Start conveyor khi co san pham
- Chay 5 giay sau khi dung
- Bao khi hoan thanh

### I/O Assignment:
```
Inputs:
- I0.0: Product Sensor (NO)
- I0.1: Start Button (NO)

Outputs:
- Q0.0: Conveyor Motor
- Q0.1: Done Light (Green)
```

### Ladder Logic:
```
Network 1: Conveyor Start
    |---| |---| |---( )---|
    | Start | Prod | Conv  |
    +-------+------+-------+

Network 2: Conveyor Stop Timer
    |---| |---|/|---| TON |---|/|---( )---|
    | Conv  | Prod | 5s   | Conv |       |
    +-------+------+-----+------+-------+

Network 3: Done Light
    |---| |---|/|---( )---|
    | Conv  | Prod | Done |
    +-------+------+------+
```

### Function Block:
```
FUNCTION_BLOCK FB_Conveyor
VAR_INPUT
    Start_Button : BOOL;
    Product_Sensor : BOOL;
END_VAR
VAR_OUTPUT
    Conveyor_Motor : BOOL;
    Done_Light : BOOL;
END_VAR
VAR
    Stop_Timer : TON;
END_VAR

IF Start_Button AND Product_Sensor THEN
    Conveyor_Motor := TRUE;
END_IF

Stop_Timer(IN := Conveyor_Motor AND NOT Product_Sensor, PT := T#5S);
IF Stop_Timer.Q THEN
    Conveyor_Motor := FALSE;
END_IF

Done_Light := NOT Conveyor_Motor AND NOT Product_Sensor;
```

## 3. BAI TAP COUNTER - PRODUCT COUNTING

### Yeu cau:
- Dem san pham qua sensor
- Hien thi len HMI
- Bao khi dat 1000

### I/O Assignment:
```
Inputs:
- I0.0: Product Sensor (NO)
- I0.1: Reset Button (NO)

Outputs:
- Q0.0: 1000 Light (Yellow)
- QW0: Count Display (HMI)
```

### Ladder Logic:
```
Network 1: Product Count
    |---| |---| CTU |---|
    | Prod | 1000 | Cnt |
    +-----+------+----+

Network 2: Reset Counter
    |---| |---| RST |---|
    | Reset | Cnt |    |
    +------+------+----+

Network 3: 1000 Light
    |---| |---( )---|
    | Cnt | Yellow |
    +-----+--------+

Network 4: Display Count
    |---| MOV |---|
    | Cnt | QW0 |
    +-----+-----+
```

### Structured Text:
```
IF Product_Sensor AND NOT Last_Product_Sensor THEN
    Product_Count := Product_Count + 1;
END_IF

IF Reset_Button THEN
    Product_Count := 0;
END_IF

IF Product_Count >= 1000 THEN
    Thousand_Light := TRUE;
ELSE
    Thousand_Light := FALSE;
END_IF

Count_Display := Product_Count;
Last_Product_Sensor := Product_Sensor;
```

## 4. BAI TAP SEQUENTIAL - BATCH PROCESS

### Yeu cau:
- Fill -> Heat -> Cool -> Drain
- Moi buoc co thoi gian
- Bao khi hoan thanh

### Sequential Function Chart:
```
+-------+     +-------+     +-------+     +-------+
| Fill  |---->| Heat  |---->| Cool  |---->| Drain |
|       |     |       |     |       |     |       |
+-------+     +-------+     +-------+     +-------+
    |             |             |             |
    v             v             v             v
+-------+     +-------+     +-------+     +-------+
|Start  |     |Level  |     |Temp   |     |Level  |
|Button |     |>=80%  |     |>=80C  |     |<=10%  |
+-------+     +-------+     +-------+     +-------+
```

### Ladder Logic:
```
Network 1: Fill Valve
    |---| |---|/|---|/|---|/|---( )---|
    | Start | Heat | Cool | Drain| Fill |
    +-------+------+-----+------+------+

Network 2: Heat Element
    |---| |---| |---|/|---|/|---( )---|
    | Level | Temp | Cool | Drain| Heat |
    +-------+------+-----+------+------+

Network 3: Cool Fan
    |---| |---| |---| |---|/|---( )---|
    | Temp | Heat | Time | Drain| Cool |
    +------+------+-----+------+------+

Network 4: Drain Valve
    |---| |---| |---| |---|---( )---|
    | Cool | Heat | Time | Fill | Drain|
    +------+------+-----+------+------+
```

## 5. BAI TAP PID - TEMPERATURE CONTROL

### Yeu cau:
- Dieu khien nhiet do 50°C
- Hien thi gia tri hien tai
- Bao khi qua nhiet

### I/O Assignment:
```
Inputs:
- IW0: Temperature Sensor (4-20mA)

Outputs:
- QW0: Heater Control (4-20mA)
- Q0.0: High Temp Alarm
```

### Structured Text with PID:
```
FUNCTION_BLOCK FB_Temp_Control
VAR_INPUT
    Temperature : REAL;
    Setpoint : REAL := 50.0;
END_VAR
VAR_OUTPUT
    Heater_Output : REAL;
    High_Alarm : BOOL;
END_VAR
VAR
    PID_Control : PID;
END_VAR

// PID Control
PID_Control(
    PV := Temperature,
    SP := Setpoint,
    XOUT := Heater_Output
);

// High Temperature Alarm
IF Temperature > 60.0 THEN
    High_Alarm := TRUE;
ELSE
    High_Alarm := FALSE;
END_IF
```

## 6. BAI TAP SAFETY - TWO-HAND CONTROL

### Yeu cau:
- Phai nhan ca 2 nut dong thoi
- Release 1 nut se dung
- Anti-tie down (0.5s)

### I/O Assignment:
```
Inputs:
- I0.0: Left Hand Button
- I0.1: Right Hand Button
- I0.2: Safety Gate

Outputs:
- Q0.0: Machine Actuator
- Q0.1: Safety Light
```

### Ladder Logic:
```
Network 1: Two-Hand Control
    |---| |---| |---| TON |---| |---( )---|
    | Left | Right | 0.5s | Anti | Machine|
    +-----+-------+------+-----+--------+

Network 2: Safety Gate
    |---|/|---|/|---( )---|
    | Gate | Machine| Safety|
    +------+--------+-------+

Network 3: Anti-Tie Down
    |---| |---|/|---( )---|
    | Left | Right| Anti |
    +-----+------+------+
    |---|/|---| |---( )---|
    | Left | Right| Anti |
    +-----+------+------+
```

## 7. BAI TAP COMMUNICATION - MODBUS TCP

### Yeu cau:
- Doc gia tri tu sensor
- Ghi dieu khien den VFD
- Bao loi giao tiep

### Structured Text:
```
FUNCTION_BLOCK FB_Modbus_Control
VAR_INPUT
    Enable : BOOL;
END_VAR
VAR_OUTPUT
    Sensor_Value : REAL;
    VFD_Speed : REAL;
    Comm_Error : BOOL;
END_VAR
VAR
    Modbus_Client : MODBUS_CLIENT;
    Read_Request : MODBUS_READ;
    Write_Request : MODBUS_WRITE;
END_VAR

IF Enable THEN
    // Read sensor value
    Read_Request(
        Client := Modbus_Client,
        Address := 40001,
        Quantity := 1,
        Data := ADR(Sensor_Value)
    );
    
    // Write VFD speed
    Write_Request(
        Client := Modbus_Client,
        Address := 40101,
        Quantity := 1,
        Data := ADR(VFD_Speed)
    );
    
    // Check communication error
    Comm_Error := Modbus_Client.Error;
END_IF
```

## 8. BAI TAP ADVANCED - PRODUCTION LINE

### Yeu cau:
- 3 station: Feed, Process, Package
- Synchronous operation
- Error detection and recovery

### State Machine in ST:
```
TYPE
    T_States : (IDLE, FEEDING, PROCESSING, PACKAGING, ERROR);
END_TYPE

VAR
    Current_State : T_States := IDLE;
    Error_Code : INT := 0;
    Cycle_Count : INT := 0;
END_VAR

CASE Current_State OF
    IDLE:
        IF Start_Button THEN
            Current_State := FEEDING;
        END_IF
        
    FEEDING:
        IF Feed_Done THEN
            Current_State := PROCESSING;
        ELSIF Feed_Timeout THEN
            Current_State := ERROR;
            Error_Code := 1;
        END_IF
        
    PROCESSING:
        IF Process_Done THEN
            Current_State := PACKAGING;
        ELSIF Process_Error THEN
            Current_State := ERROR;
            Error_Code := 2;
        END_IF
        
    PACKAGING:
        IF Package_Done THEN
            Cycle_Count := Cycle_Count + 1;
            Current_State := IDLE;
        ELSIF Package_Error THEN
            Current_State := ERROR;
            Error_Code := 3;
        END_IF
        
    ERROR:
        IF Reset_Button THEN
            Error_Code := 0;
            Current_State := IDLE;
        END_IF
END_CASE
```

## 9. TIPS & TRICKS

### Debugging:
```
// Use temporary bits for debugging
M_Debug_1 := Condition_1;
M_Debug_2 := Condition_2;

// Force outputs for testing
Q_Test_Output := M_Debug_Enable;

// Log important events
IF Important_Event THEN
    Event_Log[Log_Index] := Current_Time;
    Log_Index := Log_Index + 1;
END_IF
```

### Performance Optimization:
```
// Use edge detection instead of continuous scan
IF Rising_Edge(Input) THEN
    // Process only on change
END_IF

// Use efficient data types
VAR
    // Use BOOL instead of INT for flags
    Flag_1 : BOOL;
    // Use INT instead of DINT when possible
    Counter : INT;
END_VAR
```

### Memory Management:
```
// Clear unused variables
IF Reset_System THEN
    FOR i := 0 TO 99 DO
        Data_Array[i] := 0;
    END_FOR
END_IF

// Use structured data
TYPE
    ST_Product_Data : STRUCT
        ID : INT;
        Weight : REAL;
        Quality : BOOL;
    END_STRUCT
END_TYPE
```

## 10. NEXT STEPS

### De phat trien them:
1. **HMI Programming**: Tao giao dien dieu khien
2. **SCADA Systems**: He thong giam sat
3. **Industrial Networks**: Profibus, Profinet
4. **Safety Systems**: Safety PLC, SIL levels
5. **Advanced Control**: Motion control, robotics

### Tai lieu tham khao:
- IEC 61131-3 Standard
- Manufacturer manuals (Siemens, AB, Mitsubishi)
- Online forums and communities
- YouTube tutorials
- Online courses (Udemy, Coursera)

### Thuc te:
- Mua PLC kit thuc hanh
- Su dung simulator software
- Tham gia workshops
 Lam du an nho

---

**Chuc muc! Ban da hoan thanh khoa hoc PLC co ban.**
