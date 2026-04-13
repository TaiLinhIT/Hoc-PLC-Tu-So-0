# PHAN 4: CAC NGON NGU LAP TRINH PLC (IEC 61131-3)

## 1. GIOI THIEU IEC 61131-3

### Tiêu chuan quoc te:
- **IEC 61131-3**: Tiêu chuan lap trinh PLC
- **5 ngon ngu**: Pho bien va chuan hoa
- **Portable**: Chay tren nhieu hang PLC khac nhau
- **Structured**: Hau tro lap trinh co cau truc

### Lich su:
- **1993**: Phien ban dau tien
- **2003**: Phien ban thu 2
- **2013**: Phien ban thu 3
- **Hien tai**: Phien ban moi nhat

## 2. LADDER DIAGRAM (LD)

### Mo ta:
- Ngon ngu pho bien nhat
- Giong voi so do relay
- De hieu cho ky su dien
- Tot cho logic don gian

### Cau truc:
```
Network 1: Motor Start
    |---| |---|/|---( )---|
    | Start | Stop | Motor |
    +------+-----+-------+
```

### Cu phap:
```
|--| |--|  : Normally Open
|--|/|--|  : Normally Closed  
|--( )--|  : Coil
|--( )--|  : Set Coil
|--( )--|  : Reset Coil
|--( )--|  : Timer/Counter
```

### Ung dung tot:
- Logic dieu khien don gian
- Interlock va safety
- Sequential control
- Ky su dien moi hoc

### Vi du thuc te:
```
Network 1: Emergency Stop
    |---|/|---| |---( )---|
    | E-Stop | Reset | System |
    +--------+-------+--------+

Network 2: Motor Control  
    |---| |---| |---| TON |---( )---|
    | Start | Motor | 5s   | Motor |
    +------+-------+------+-------+
```

## 3. FUNCTION BLOCK DIAGRAM (FBD)

### Mo ta:
- Lap trinh theo block
- Giong voi flowchart
- De hieu quy trinh
- Tot cho algorithm phuc tap

### Cau truc:
```
+-------+     +-------+     +-------+
|  AND  |---->|  OR   |----|  OUT  |
+-------+     +-------+     +-------+
   ^ ^           ^ ^           ^
   | |           | |           | 
Input1 Input2  Input3 Input4   Output
```

### Cu phap:
```
AND, OR, NOT, XOR
ADD, SUB, MUL, DIV
GT, GE, LT, LE, EQ, NE
TON, TOF, TP
CTU, CTD, CTUD
MOVE, SEL, MUX
```

### Ung dung tot:
- Algorithm toan hoc
- Xu ly tin hieu
- Control loop
- Function phuc tap

### Vi du thuc te:
```
      +-----+     +-----+     +-----+
I0.0 | AND |---->| GT  |---->| Q0.0|
---->|     |     | >10 |     |     |
I0.1 |     |     +-----+     +-----+
---->+-----+        ^
                  |
                +-----+
                | MW10|
                +-----+
```

## 4. STRUCTURED TEXT (ST)

### Mo ta:
- Ngon ngu cao cap
- Giong Pascal/C
- Manh me va linh hoat
- Tot cho algorithm phuc tap

### Cu phap co ban:
```
IF condition THEN
    (* statements *)
ELSIF condition THEN  
    (* statements *)
ELSE
    (* statements *)
END_IF

WHILE condition DO
    (* statements *)
END_WHILE

FOR counter := start TO end DO
    (* statements *)
END_FOR
```

### Toan tu:
```
:=  : Assignment
+ - * / : Arithmetic
> < >= <= = <> : Comparison
AND OR NOT XOR : Logical
& : String concatenation
```

### Vi du thuc te:
```
IF I_Start_Button AND NOT I_Emergency_Stop THEN
    Motor_Control := TRUE;
    Timer_Start := TRUE;
ELSE
    Motor_Control := FALSE;
    Timer_Start := FALSE;
END_IF

IF Timer_Done THEN
    Product_Count := Product_Count + 1;
    IF Product_Count >= 100 THEN
        Alarm_Light := TRUE;
    END_IF;
END_IF
```

## 5. SEQUENTIAL FUNCTION CHART (SFC)

### Mo ta:
- Lap trinh theo buoc
- Gionh voi state machine
- De hieu quy trinh
- Tot cho sequential control

### Cac thanh phan:
```
+-----+     +-----+     +-----+
|Step |---->|Step |---->|Step |
|  1  |     |  2  |     |  3  |
+-----+     +-----+     +-----+
    |           |           |
    v           v           v
+-----+     +-----+     +-----+
|Trans|     |Trans|     |Trans|
|  1  |     |  2  |     |  3  |
+-----+     +-----+     +-----+
```

### Cu phap:
```
STEP Step_Name:
    (* Actions *)
END_STEP

TRANSITION Transition_Name:
    := Condition;
END_TRANSITION
```

### Ung dung tot:
- Batch process
- Sequential control  
- State machine
- Complex sequences

### Vi du thuc te:
```
+-------+     +-------+     +-------+
| Start |---->| Heat  |---->| Cool  |
|       |     |       |     |       |
+-------+     +-------+     +-------+
    |             |             |
    v             v             v
+-------+     +-------+     +-------+
|Start  |     |Temp   |     |Temp   |
|Button |     |>=80C  |     |<=30C  |
+-------+     +-------+     +-------+
```

## 6. INSTRUCTION LIST (IL)

### Mo ta:
- Ngon ngu assembly
- Ngon hon cac ngon ngu khac
- Hieu nang cao
- Dang it su dung

### Cu phap:
```
LD  I0.0      (* Load Input 0.0 *)
AND I0.1      (* AND with Input 0.1 *)
ST  Q0.0      (* Store to Output 0.0 *)

LD  MW10      (* Load Memory Word 10 *)
ADD 5         (* Add 5 *)
ST  MW12      (* Store to Memory Word 12 *)
```

### Lenh co ban:
```
LD  : Load
LDN : Load Negated  
ST  : Store
S   : Set
R   : Reset
AND, OR, XOR, NOT
ADD, SUB, MUL, DIV
JMP, CAL, RET
```

## 7. SO SANH CAC NGON NGU

### Bang so sanh:
| Ngon ngu | Do kho | Hieu nang | Ung dung |
|----------|--------|------------|----------|
| LD       | Thap   | Trung      | Logic don gian |
| FBD      | Trung  | Cao        | Algorithm |
| ST       | Cao    | Rat cao    | Algorithm phuc tap |
| SFC      | Trung  | Trung      | Sequential control |
| IL       | Cao    | Rat cao    | Optimization |

### Lua chon ngon ngu:
- **LD**: Logic dieu khien, interlock
- **FBD**: Xu ly tin hieu, control loop
- **ST**: Algorithm toan hoc, function phuc tap
- **SFC**: Sequential process, state machine
- **IL**: Code optimization, hieu nang cao

## 8. FUNCTION & FUNCTION BLOCK

### Function:
- Khong co trang thai
- Input -> Output
- Reusable
- Ex: ADD, SUB, SQRT

```
FUNCTION ADD : INT
VAR_INPUT
    A, B : INT;
END_VAR
ADD := A + B;
END_FUNCTION
```

### Function Block:
- Co trang thái
- Co internal memory
- Instance-based
- Ex: TON, CTU

```
FUNCTION_BLOCK TON
VAR_INPUT
    IN : BOOL;
    PT : TIME;
END_VAR
VAR_OUTPUT
    Q : BOOL;
    ET : TIME;
END_VAR
VAR
    StartTime : TIME;
END_VAR
```

## 9. PROGRAM ORGANIZATION

### Program Structure:
```
PROGRAM Main
    VAR
        (* Global variables *)
    END_VAR
    
    (* Program code *)
    
END_PROGRAM

FUNCTION_BLOCK FB_Motor
    VAR
        (* Local variables *)
    END_VAR
    
    (* Function block code *)
    
END_FUNCTION_BLOCK
```

### Data Types:
```
BOOL    : Boolean (TRUE/FALSE)
INT     : Integer (-32768 to 32767)
DINT    : Double Integer
REAL    : Real number
TIME    : Time duration
DATE    : Date
STRING  : Text string
ARRAY   : Array of elements
STRUCT  : Structure
```

## 10. BEST PRACTICES

### Naming:
```
- Descriptive: Motor_Start_Button
- Consistent: I_xxx, Q_xxx, M_xxx
- No spaces: Use underscores
- Case sensitive: Be consistent
```

### Commenting:
```
(* This is a block comment *)
// This is a line comment
```

### Modular Programming:
1. **Divide**: Chia thanh cac block nho
2. **Reuse**: Tao function co the su dung lai
3. **Test**: Kiem tra tung module
4. **Document**: Ghi chu ro rang

### Error Handling:
```
IF Error_Code <> 0 THEN
    Alarm_Light := TRUE;
    Error_Message := Get_Error_Text(Error_Code);
    Log_Error(Error_Code);
END_IF
```

---

**Tiep theo**: Xem file `05-thuc-hanh-vi-du.md` de bat dau thuc hanh voi cac vi du cu the.
