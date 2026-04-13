# PHAN 3: LAP TRINH PLC CO BAN

## 1. NGUYEN TAC HOAT DONG CUA PLC

### Chu ky quet (Scan Cycle):
```
+---------------------+
| 1. Read Inputs      |
+---------------------+
| 2. Execute Program  |
+---------------------+
| 3. Update Outputs   |
+---------------------+
| 4. Housekeeping     |
+---------------------+
|    <- Repeat ->     |
```

### Thoi gian quet (Scan Time):
- **PLC nho**: 1-10ms
- **PLC trung binh**: 0.5-5ms
- **PLC lon**: 0.1-2ms

### Yeu tuong quan trong:
- **Deterministic**: Thuc thi co dinh
- **Real-time**: Phan hoi nhanh
- **Sequential**: Thuc thi tuan tu

## 2. CONCEPT CO BAN

### Bit vs Word:
- **Bit**: 0 hoac 1 (ON/OFF)
- **Byte**: 8 bits
- **Word**: 16 bits  
- **DWord**: 32 bits

### Memory Addressing:
```
Format: [Area][Address].[Bit]

Vi du:
- I0.0  : Input 0, Bit 0
- Q0.1  : Output 0, Bit 1  
- M10.2 : Memory 10, Bit 2
- T5    : Timer 5
- C3    : Counter 3
```

### Areas:
| Area | Ten | Muc dich |
|------|-----|----------|
| I    | Input | Doc tin hieu vao |
| Q    | Output | Ghi tin hieu ra |
| M    | Memory | Luu trang thai noi bo |
| T    | Timer | Thoi gian |
| C    | Counter | Dem |
| DB   | Data Block | Du lieu nguoi dung |

## 3. LOGIC CO BAN

### AND Logic:
```
Input1    Input2    Output
  0          0          0
  0          1          0
  1          0          0
  1          1          1
```

### OR Logic:
```
Input1    Input2    Output
  0          0          0
  0          1          1
  1          0          1
  1          1          1
```

### NOT Logic:
```
Input    Output
  0        1
  1        0
```

### NAND Logic:
```
Input1    Input2    Output
  0          0          1
  0          1          1
  1          0          1
  1          1          0
```

### NOR Logic:
```
Input1    Input2    Output
  0          0          1
  0          1          0
  1          0          0
  1          1          0
```

## 4. LADDER LOGIC FUNDAMENTALS

### Ky hieu co ban:
```
|--| |--|  : Normally Open Contact (NO)
|--|/|--|  : Normally Closed Contact (NC)
|--( )--|  : Coil/Output
|--( )--|  : Latched Output
|--( )--|  : Timer
|--( )--|  : Counter
```

### Cau truc ladder:
```
Power Rail      Network         Power Rail
    |                               |
    |--| |--| |--( )--|               |
    |   Start  Motor                |
    |                               |
    |--|/|--| |--( )--|               |
    |   Stop   Motor                |
    |                               |
```

### Quy tac ladder:
1. **Left to Right**: Luon tu trai qua phai
2. **Top to Bottom**: Tu tren xuong duoi
3. **Power Flow**: Phai co duong dien
4. **No Cross**: Khong giao nhau

## 5. TIMER

### Cac loai Timer:
- **TON (On-Delay Timer)**: Bat sau thoi gian delay
- **TOF (Off-Delay Timer)**: Tat sau thoi gian delay  
- **TP (Pulse Timer)**: Xung co dinh thoi gian
- **TONR (Retentive Timer)**: Giu gia tri khi mat dien

### Timer On-Delay (TON):
```
|--| |--|---| TON |---|--( )--|
|  Enable   |  PT  |  | Done  |
            |  ET  |         |
            +------+         |
```

**Hoat dong:**
- Enable = 1: Bat dau dem
- ET >= PT: Done = 1
- Enable = 0: Reset timer

### Tham so Timer:
- **PT (Preset Time)**: Thoi gian cai dat
- **ET (Elapsed Time)**: Thoi gian da troi qua
- **Q/Done**: Tin hieu hoan thanh

### Don vi thoi gian:
- **ms**: Millisecond (1/1000 giay)
- **s**: Second (giay)
- **min**: Minute (phut)
- **h**: Hour (gio)

## 6. COUNTER

### Cac loai Counter:
- **CTU (Count Up)**: Dem len
- **CTD (Count Down)**: Dem xuong
- **CTUD (Count Up/Down)**: Dem len/xuong

### Count Up Counter (CTU):
```
|--| |--|---| CTU |---|--( )--|
|  Count   |  PV  |  | Done  |
|          |  CV  |         |
|--| |--|---| RST  |         |
|  Reset   +------+         |
```

**Hoat dong:**
- Count = 0->1: CV = CV + 1
- CV >= PV: Done = 1
- Reset = 1: CV = 0, Done = 0

### Tham so Counter:
- **PV (Preset Value)**: Gia tri cai dat
- **CV (Current Value)**: Gia tri hien tai
- **Q/Done**: Tin hieu hoan thanh
- **R/Reset**: Tin hieu reset

## 7. COMPARATORS

### Cac phep so sanh:
- **EQ (Equal)**: BANG
- **NE (Not Equal)**: KHAC
- **GT (Greater Than)**: LON HON
- **GE (Greater Equal)**: LON HON HOAC BANG
- **LT (Less Than)**: NHO HON
- **LE (Less Equal)**: NHO HON HOAC BANG

### Vi du Comparator:
```
|--| CMP |---|--( )--|
|  >=10  |  | Alarm |
|  Value |         |
+--------+         |
```

## 8. ARITHMETIC

### Cac phep toan:
- **ADD**: Cong
- **SUB**: Tru
- **MUL**: Nhan
- **DIV**: Chia
- **MOD**: Lay du
- **SQRT**: Can bac hai
- **SIN/COS/TAN**: Ham luong giac

### Vi du Arithmetic:
```
|--| ADD |---| OUT1 |
|  A + B |   | Sum |
+--------+   +-----+

|--| SUB |---| OUT2 |
|  A - B |   | Diff |
+--------+   +------+
```

## 9. MOVE/ASSIGNMENT

### Lenh MOVE:
```
|--| MOV |---| DEST |
|  SRC  |   |      |
+-------+   +------+
```

### Vi du:
```
|--| MOV |---| MW10 |
|  100  |   |      |
+-------+   +------+

|--| MOV |---| QW0  |
|  MW10 |   |      |
+-------+   +------+
```

## 10. JUMP & CALL

### Conditional Jump:
```
|--| JMP |---| Label |
|  Cond |   |       |
+-------+   +-------+

| Label: |
|  Code   |
```

### Subroutine Call:
```
|--| CALL |---| Sub1 |
|  Cond  |   |      |
+--------+   +------+

| Sub1:  |
|  Code   |
|  RET    |
```

## 11. BEST PRACTICES

### Naming Convention:
```
- Input: I_Start_Button, I_Emergency_Stop
- Output: Q_Motor1, Q_Lamp_Red  
- Timer: T_Motor_Delay, T_Cycle_Time
- Counter: C_Product_Count, C_Error_Count
- Memory: M_System_Ready, M_Alarm_Active
```

### Commenting:
```
Network 1: Start Motor Control
|--| |--|---| TON |---|--( )--|
|  Start  | 5s  |  | Motor |
|  Button |     |         |
+--------+-----+         |
```

### Error Handling:
```
|--| CMP |---|--( )--|
|  >=100 |  | Alarm |
|  Error |         |
+--------+         |

|--| |--|---| SET |---|--( )--|
| Alarm |  | RST |  | Reset |
|        |  +----+  |       |
+--------+          +-------+
```

### Structured Programming:
1. **Modular**: Chia thanh cac block nho
2. **Reusable**: Tao function co the su dung lai
3. **Maintainable**: De doc, de sua
4. **Testable**: De kiem tra tung phan

---

**Tiep theo**: Xem file `04-ngon-ngu-lap-trinh.md` de hieu ro ve cac ngon ngu lap trinh PLC.
