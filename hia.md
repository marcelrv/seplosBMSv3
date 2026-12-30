# HIA table
History info: one stored history record

40 (0x28) registers, 0x1600 to 0x1627.

## Reading history records

The protocol documents say that reading history is non-standard. The start register is always 0x7000, and the "number of registers" field selects the record:

| **start register** | **number of registers** | **returns**          |
|--------------------|-------------------------|----------------------|
| 0x7000             | 0x55AA                  | first history record |
| 0x7000             | 0xAA55                  | next history record  |

Error code 0x81 means there is no history record.

The documents do not show a request or response frame for this. The addresses below describe the record layout, and have not been verified against a BMS.

## Record layout

| **"ID"** | **rtuAddress** | **description zh-CN** | **description en-US**                        | **byte** | **byteIndex** | **unit** | **scale** | **hasSign** | **R/W** | **datatype** |
|----------|----------------|-----------------------|----------------------------------------------|----------|---------------|----------|-----------|-------------|---------|--------------|
| 1        | 1600           | 剩余数据条目                | Remaining record number                      | 4        | 0             | -        | 1         | 0           | R       | UINT32       |
| 2        | 1602           | 日期和时间                 | Record date and time                         | 8        | 4             | -        | -         | 0           | R       | Date         |
| 3        | 1606           | 系统状态代码                | System state code                            | 1        | 12            | -        | -         | 0           | R       | HEX          |
| 4        | 1606           | 电压事件代码                | Voltage event code                           | 1        | 13            | -        | -         | 0           | R       | HEX          |
| 5        | 1607           | 电芯温度事件代码              | Cell temperature event code                  | 1        | 14            | -        | -         | 0           | R       | HEX          |
| 6        | 1607           | 环境温度、功率温度事件代码         | Environment and power temperature event code | 1        | 15            | -        | -         | 0           | R       | HEX          |
| 7        | 1608           | 电流事件代码1               | Current event code 1                         | 1        | 16            | -        | -         | 0           | R       | HEX          |
| 8        | 1608           | 电流事件代码2               | Current event code 2                         | 1        | 17            | -        | -         | 0           | R       | HEX          |
| 9        | 1609           | 剩余容量告警                | Residual capacity code                       | 1        | 18            | -        | -         | 0           | R       | HEX          |
| 10       | 1609           | FET状态代码               | FET event code                               | 1        | 19            | -        | -         | 0           | R       | HEX          |
| 11       | 160A           | 均衡状态代码                | Equalization state code                      | 1        | 20            | -        | -         | 0           | R       | HEX          |
| 12       | 160A           | 硬件失效代码                | Hard fault event code                        | 1        | 21            | -        | -         | 0           | R       | HEX          |
| 13       | 160B           | 总压                    | Pack voltage                                 | 2        | 22            | V        | 0.01      | 0           | R       | UINT16       |
| 14       | 160C           | 电流                    | Current                                      | 2        | 24            | A        | 0.01      | 1           | R       | INT16        |
| 15       | 160D           | 剩余容量                  | Remaining capacity                           | 2        | 26            | Ah       | 0.01      | 0           | R       | UINT16       |
| 16       | 160E           | 电芯01电压                | Cell01 voltage                               | 2        | 28            | V        | 0.001     | 0           | R       | UINT16       |
| 17       | 160F           | 电芯02电压                | Cell02 voltage                               | 2        | 30            | V        | 0.001     | 0           | R       | UINT16       |
| 18       | 1610           | 电芯03电压                | Cell03 voltage                               | 2        | 32            | V        | 0.001     | 0           | R       | UINT16       |
| 19       | 1611           | 电芯04电压                | Cell04 voltage                               | 2        | 34            | V        | 0.001     | 0           | R       | UINT16       |
| 20       | 1612           | 电芯05电压                | Cell05 voltage                               | 2        | 36            | V        | 0.001     | 0           | R       | UINT16       |
| 21       | 1613           | 电芯06电压                | Cell06 voltage                               | 2        | 38            | V        | 0.001     | 0           | R       | UINT16       |
| 22       | 1614           | 电芯07电压                | Cell07 voltage                               | 2        | 40            | V        | 0.001     | 0           | R       | UINT16       |
| 23       | 1615           | 电芯08电压                | Cell08 voltage                               | 2        | 42            | V        | 0.001     | 0           | R       | UINT16       |
| 24       | 1616           | 电芯09电压                | Cell09 voltage                               | 2        | 44            | V        | 0.001     | 0           | R       | UINT16       |
| 25       | 1617           | 电芯10电压                | Cell10 voltage                               | 2        | 46            | V        | 0.001     | 0           | R       | UINT16       |
| 26       | 1618           | 电芯11电压                | Cell11 voltage                               | 2        | 48            | V        | 0.001     | 0           | R       | UINT16       |
| 27       | 1619           | 电芯12电压                | Cell12 voltage                               | 2        | 50            | V        | 0.001     | 0           | R       | UINT16       |
| 28       | 161A           | 电芯13电压                | Cell13 voltage                               | 2        | 52            | V        | 0.001     | 0           | R       | UINT16       |
| 29       | 161B           | 电芯14电压                | Cell14 voltage                               | 2        | 54            | V        | 0.001     | 0           | R       | UINT16       |
| 30       | 161C           | 电芯15电压                | Cell15 voltage                               | 2        | 56            | V        | 0.001     | 0           | R       | UINT16       |
| 31       | 161D           | 电芯16电压                | Cell16 voltage                               | 2        | 58            | V        | 0.001     | 0           | R       | UINT16       |
| 32       | 161E           | 电池温度1                 | Cell temperature 1                           | 2        | 60            | ℃        | 0.1       | 0           | R       | UINT16       |
| 33       | 161F           | 电池温度2                 | Cell temperature 2                           | 2        | 62            | ℃        | 0.1       | 0           | R       | UINT16       |
| 34       | 1620           | 电池温度3                 | Cell temperature 3                           | 2        | 64            | ℃        | 0.1       | 0           | R       | UINT16       |
| 35       | 1621           | 电池温度4                 | Cell temperature 4                           | 2        | 66            | ℃        | 0.1       | 0           | R       | UINT16       |
| 36       | 1622-1625      | 预留                    | Reserved                                     | 8        | 68            | -        | -         | -           | -       | -            |
| 37       | 1626           | 环境温度                  | Environment temperature                      | 2        | 76            | ℃        | 0.1       | 0           | R       | UINT16       |
| 38       | 1627           | 功率温度                  | Power temperature                            | 2        | 78            | ℃        | 0.1       | 0           | R       | UINT16       |

- Temperatures are in Kelvin, in steps of 0.1 K: ℃ = (raw - 2731) / 10.
- The word order of the UINT32 at 0x1600 is not documented.
- The date is 8 bytes: year (low byte, then high byte), month, day, hour, minute, second, reserved.
- Registers 0x1606 to 0x160A each hold two status bytes. They are listed in the order of the protocol document; which one is the high byte has not been verified.

## Status bytes

The names follow the [V0.3 translation](https://github.com/syssi/esphome-seplos-bms/blob/main/docs/XZH%20BMS%20Modbus-RTU%20Protocol%20V0.3.md), which mostly matches the bit names in [PIC](pic.md). The [V0.1 protocol PDF](docu/BMS3.0%20Modbus-RTU%20Protocol.pdf) differs in three places, so treat these as uncertain:

- Current event 2, bit 1: reserved in V0.1.
- Residual capacity, bit 6: reserved in V0.1.
- Equalization state: V0.1 points this byte to its table TB08 (low SOC alarm, intermittent charge, external switch control, static standby and sleep mode, history data recording, under SOC protect, active and passive limited current).

[PIC](pic.md#uncertain-entries) also differs in two places:

- Current event 2, bit 6: "-" (reserved) here, "zero point uncalibrated" in PIC (0x126E).
- Residual capacity, bit 6: "gyro lockout" here, reserved in PIC (0x1276).

| **bit** | **System state** | **Voltage event**             | **Cell temperature event**       | **Env. and power temp. event** |
|---------|------------------|-------------------------------|----------------------------------|--------------------------------|
| 0       | Discharge        | Cell high voltage alarm       | Charge high temp. alarm          | High env. temp. alarm          |
| 1       | Charge           | Cell over voltage protection  | Charge over temp. protection     | Over env. temp. protection     |
| 2       | Floating charge  | Cell low voltage alarm        | Charge low temp. alarm           | Low env. temp. alarm           |
| 3       | Full charge      | Cell under voltage protection | Charge under temp. protection    | Under env. temp. protection    |
| 4       | Standby mode     | Pack high voltage alarm       | Discharge high temp. alarm       | High power temp. alarm         |
| 5       | Turn off         | Pack over voltage protection  | Discharge over temp. protection  | Over power temp. protection    |
| 6       | -                | Pack low voltage alarm        | Discharge low temp. alarm        | Cell temp. low heating         |
| 7       | -                | Pack under voltage protection | Discharge under temp. protection | -                              |

| **bit** | **Current event 1**                            | **Current event 2**           | **Residual capacity** |
|---------|------------------------------------------------|-------------------------------|-----------------------|
| 0       | Charge current alarm                           | Output short latch up         | -                     |
| 1       | Charge over current protection                 | Reverse connection protection | -                     |
| 2       | Charge second level current protection         | Second charge latch up        | SOC alarm             |
| 3       | Discharge current alarm                        | Second discharge latch up     | SOC protection        |
| 4       | Discharge over current protection              | -                             | Cell diff alarm       |
| 5       | Discharge second level over current protection | -                             | -                     |
| 6       | Output short circuit protection                | -                             | Gyro lockout          |
| 7       | -                                              | -                             | -                     |

| **bit** | **FET event**           | **Equalization state**             | **Hard fault**          |
|---------|-------------------------|------------------------------------|-------------------------|
| 0       | Discharge FET on        | Balancing module on                | NTC fault               |
| 1       | Charge FET on           | Static balancing indication        | AFE fault               |
| 2       | Current limiting FET on | Static balancing timeout           | Charge mosfets fault    |
| 3       | Heating on              | Balancing inhibited by temperature | Discharge mosfets fault |
| 4       | -                       | Cell failure alarm                 | Cell fault              |
| 5       | -                       | -                                  | Break line fault        |
| 6       | -                       | -                                  | Key fault               |
| 7       | -                       | -                                  | Aerosol alarm           |

## Sources

Based on [BMS3.0 Modbus-RTU Protocol.pdf](docu/BMS3.0%20Modbus-RTU%20Protocol.pdf) (V0.1) and checked against the [XZH BMS Modbus-RTU Protocol](https://github.com/syssi/esphome-seplos-bms/blob/main/docs/XZH%20BMS%20Modbus-RTU%20Protocol.md) and its [V0.3 translation](https://github.com/syssi/esphome-seplos-bms/blob/main/docs/XZH%20BMS%20Modbus-RTU%20Protocol%20V0.3.md) in [syssi/esphome-seplos-bms](https://github.com/syssi/esphome-seplos-bms) (Apache License 2.0).
