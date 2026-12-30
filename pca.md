# PCA table
Protocol control: inverter protocol selection (called PCT, "PCS control", in the protocol documents)

36 (0x24) registers, 0x1800 to 0x1823. Writing to this block changes the settings of the BMS.

| **"ID"** | **rtuAddress** | **description zh-CN** | **description en-US**         | **byte** | **byteIndex** | **unit** | **scale** | **hasSign** | **R/W** | **datatype** |
|----------|----------------|-----------------------|-------------------------------|----------|---------------|----------|-----------|-------------|---------|--------------|
| 1        | 1800           | 逆变器协议切换               | Inverter protocol type switch | 2        | 0             | -        | 1         | 0           | R/W     | UINT16       |
| 2        | 1801           | 逆变器速率信息               | Inverter baud rate            | 2        | 2             | kbps/bps | 1         | 0           | R       | UINT16       |
| 3        | 1802           | 逆变器名称                 | Inverter name                 | 32       | 4             | -        | -         | 0           | R       | ASCII        |
| 4        | 1812           | 协议名称                  | Protocol support name         | 32       | 36            | -        | -         | 0           | R       | ASCII        |
| 5        | 1822           | 协议版本                  | Protocol version              | 2        | 68            | -        | -         | 0           | R       | ASCII        |
| 6        | 1823           | 逆变器协议预取               | Inverter protocol pre-switch  | 2        | 70            | -        | 1         | 0           | R/W     | UINT16       |

The function of 0x1823 is not documented, and the sources name it differently: "pre-switch" in the V0.1 PDF, "pre-fetch" (the meaning of the Chinese label) in the V0.3 translation. Do not write it without knowing what it does.

## Protocol type (0x1800)

The protocol numbers are probably those of the [PCT table](spa.md#pct-table). The sources do not agree on which byte of the register holds the number:

- Captured responses show `00 00` with protocol name "Pylon CAN Protocol" (ID 0), and `05 00` with "Victron Can Protocol" (ID 5). Here the number is in the high byte.
- The [V0.3 translation](https://github.com/syssi/esphome-seplos-bms/blob/main/docs/XZH%20BMS%20Modbus-RTU%20Protocol%20V0.3.md) reports, from Seplos, that writing the value 0x0001 selects Growatt CAN (ID 1). Here the number is in the low byte.

Read the register back and check the protocol name before relying on a written value.

## Example

Two responses captured over Bluetooth (function 0x04, device 0xE0, 72 data bytes):

| **rtuAddress** | **field**                  | **SG16S200A-SP57B-A** | **SP05B2312190075**     |
|----------------|----------------------------|-----------------------|-------------------------|
| 1800           | Protocol type switch (raw) | 0x0000                | 0x0500                  |
| 1801           | Baud rate                  | 500                   | 500                     |
| 1802           | Inverter name              | SUN-3.6K-SG03P1-EU    | MultiPlus-II 48/3000/35 |
| 1812           | Protocol support name      | Pylon CAN Protocol    | Victron Can Protocol    |
| 1822           | Protocol version           | 20                    | 10                      |
| 1823           | Protocol pre-switch        | 0x0000                | 0x0000                  |

## Sources

Based on [BMS3.0 Modbus-RTU Protocol.pdf](docu/BMS3.0%20Modbus-RTU%20Protocol.pdf) (V0.1) and checked against the [XZH BMS Modbus-RTU Protocol](https://github.com/syssi/esphome-seplos-bms/blob/main/docs/XZH%20BMS%20Modbus-RTU%20Protocol.md) and its [V0.3 translation](https://github.com/syssi/esphome-seplos-bms/blob/main/docs/XZH%20BMS%20Modbus-RTU%20Protocol%20V0.3.md) in [syssi/esphome-seplos-bms](https://github.com/syssi/esphome-seplos-bms) (Apache License 2.0). The example values come from that repository's [test frames](https://github.com/syssi/esphome-seplos-bms/blob/main/tests/components/seplos_bms_v3_ble/frames.h) and [captured frames](https://github.com/syssi/esphome-seplos-bms/blob/main/docs/pdus/v3/SP05B2312190075-via-frames.txt) (the latter file is named VIA, but holds this block).
