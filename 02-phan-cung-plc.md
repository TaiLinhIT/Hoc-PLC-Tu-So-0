# PHAN 2: PHAN CUNG PLC

## 1. CAU TRUC TONG QUAN PLC

### Cac thanh phan chinh:
```
+---------------------------------+
|         PLC UNIT                |
|  +---------------------------+  |
|  |    CPU (Processing Unit) |  |
|  +---------------------------+  |
|  |      Memory (RAM/ROM)     |  |
|  +---------------------------+  |
|  |   Power Supply Unit       |  |
|  +---------------------------+  |
|  |   Input/Output Modules    |  |
|  +---------------------------+  |
|  |   Communication Ports     |  |
|  +---------------------------+  |
+---------------------------------+
```

## 2. CPU (CENTRAL PROCESSING UNIT)

### Vai tro:
- "Bo nao" cua PLC
- Thuc thi chuong trinh lap trinh
- Xu ly du lieu tu Input/Output
- Dieu khien toan bo he thong

### Cac loai CPU:
- **Compact CPU**: CPU + I/O trong cung 1 module
- **Modular CPU**: CPU rieng, I/O module rieng
- **Rack-based CPU**: CPU trong rack, co the mo rong

### Tinh nang:
- **Toc do xu ly**: Tinh theo ms/k instruction
- **Bo nho**: RAM (chay chuong trinh), ROM (he dieu hanh)
- **Ports**: USB, Ethernet, Serial

## 3. BO NHO (MEMORY)

### Loai bo nho:
| Loai bo nho | Muc dich | Tinh chat |
|-------------|----------|-----------|
| **RAM** | Luu chuong trinh, du lieu | Mat khi mat dien |
| **ROM** | He dieu hanh PLC | Khong the thay doi |
| **EEPROM** | Luu chuong trinh nguon | Giu khi mat dien |
| **Flash** | Luu firmware, data | Co the ghi lai |

### Dung luong bo nho:
- **PLC nho**: 4KB - 64KB
- **PLC trung binh**: 64KB - 512KB  
- **PLC lon**: 512KB - 2MB+

## 4. POWER SUPPLY (NGUON DIEN)

### Chuc nang:
- Chuyen doi nguon AC sang DC
- Cung dien cho toan bo PLC
- Bao ve qua ap, qua dong

### Cac loai nguon:
- **AC Power**: 100-240VAC -> 24VDC
- **DC Power**: 24VDC truc tiep
- **Battery Backup**: Du phong khi mat dien

### Dac diem ky thuat:
- **Efficiency**: >85%
- **Ripple**: <1%
- **Protection**: OVP, OCP, SCP

## 5. INPUT MODULES (MODULE VAO)

### Vai tro:
- Nhan tin hieu tu thiet bi ngoai vi
- Chuyen doi tin hieu analog/digital
- Cach ly dien giua PLC va ngoai vi

### Digital Input Module:
- **Tin hieu**: 0V/24VDC, 0V/220VAC
- **Loai**: Sink/Source, AC/DC
- **Toc do**: 1ms - 10ms

### Analog Input Module:
- **Tin hieu**: 4-20mA, 0-10V, thermocouple
- **Do phan giai**: 8bit, 12bit, 16bit
- **Channel**: 4, 8, 16 channels

### Vi du thiet bi Input:
- **Digital**: Button, switch, sensor, limit switch
- **Analog**: Temperature sensor, pressure sensor, flow meter

## 6. OUTPUT MODULES (MODULE RA)

### Vai tro:
- Dieu khien thiet bi ngoai vi
- Cung cap day duong/signal
- Cach ly va bao ve PLC

### Digital Output Module:
- **Relay Output**: Dieu khien AC/DC, day duong cao
- **Transistor Output**: Nhanh, chi DC
- **Triac Output**: AC, nhanh

### Analog Output Module:
- **Tin hieu**: 4-20mA, 0-10V
- **Do phan giai**: 12bit, 16bit
- **Load**: 750 ohm (current), 1k ohm (voltage)

### Vi du thiet bi Output:
- **Digital**: Motor, relay, solenoid valve, lamp
- **Analog**: VFD, servo drive, control valve

## 7. COMMUNICATION MODULES

### Cac giao tieu tieu chuan:
- **Serial**: RS-232, RS-485, RS-422
- **Ethernet**: TCP/IP, Modbus TCP, Profinet
- **Fieldbus**: Profibus, DeviceNet, CANopen
- **Wireless**: WiFi, Bluetooth

### Module giao tieu:
- **Ethernet Module**: Ket noi LAN, Internet
- **Serial Module**: Ket noi HMI, SCADA
- **Fieldbus Module**: Ket noi thiet bi fieldbus

## 8. SPECIAL MODULES

### High-Speed Counter:
- Dem xung cao toc do (100kHz+)
- Dung cho encoder, flow meter

### Motion Control:
- Dieu khien servo, stepper motor
- PTP, interpolation control

### PID Control:
- Dieu khien nhiet do, ap suat, luong
- Auto-tuning function

## 9. PLC SIZES & TYPES

### Micro/Compact PLC:
- **I/O**: 10-40 points
- **Ung dung**: May nho, dieu khien don gian
- **Vi du**: Siemens S7-200, AB MicroLogix

### Small PLC:
- **I/O**: 40-256 points  
- **Ung dung**: May trung binh, dong chuyen nho
- **Vi du**: Siemens S7-1200, AB CompactLogix

### Medium PLC:
- **I/O**: 256-2048 points
- **Ung dung**: Dong chuyen lon, he thong phuc tap
- **Vi du**: Siemens S7-300, AB ControlLogix

### Large PLC:
- **I/O**: 2048+ points
- **Ung dung**: Nha may lon, he thong phan tan
- **Vi du**: Siemens S7-400, AB ControlLogix XT

## 10. MONTAGE & INSTALLATION

### Cac kieu mount:
- **Panel Mount**: Lap trong tui dieu khien
- **DIN Rail Mount**: Lap trên thanh DIN
- **Rack Mount**: Lap trong rack system

### Yeu cau moi truong:
- **Nhiet do**: 0-60°C (hoat dong)
- **Do am**: 5-95% (khong dong suong)
- **Chong rung**: 10-2000Hz, 1g
- **EMC**: IEC 61131-2

### Ket noi day:
- **Power cable**: Day quyen, co bao ve
- **I/O cable**: Day truyen tin co chan
- **Communication cable**: Day co chan, cat 5/6

## 11. WIRING BASICS

### Power wiring:
```
AC Power -> Power Supply -> PLC
                      -> I/O Modules
                      -> Sensors
```

### Input wiring:
```
Sensor -> Input Module -> CPU
+24V   -> Sensor       -> Input Module
GND    -> Sensor       -> Input Module
```

### Output wiring:
```
CPU -> Output Module -> Load
                    -> Power Supply
                    -> GND
```

### Quy tac wiring:
1. **Cach ly day**: Day power va signal rieng
2. **Noi day**: Dung terminal block, co chan
3. **Grounding**: Day ground duong kinh thich hop
4. **Shielding**: Day analog co shielding

---

**Tiep theo**: Xem file `03-lap-trinh-co-ban.md` de hieu ve nguyen tac lap trinh PLC.
