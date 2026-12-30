# VIA table
Version info A: manufacturer, product and serial number info

Read 51 (0x33) input registers from 0x1700 (function 0x04).

| **"ID"** | **rtuAddress** | **description zh-CN** | **description en-US**        | **byte** | **byteIndex** | **unit** | **scale** | **hasSign** | **R/W** | **datatype** |
|----------|----------------|-----------------------|------------------------------|----------|---------------|----------|-----------|-------------|---------|--------------|
| 1        | 1700           | 制造商名称                 | Manufacturer name            | 20       | 0             | -        | -         | 0           | R       | ASCII        |
| 2        | 170A           | 设备名称                  | Device name                  | 20       | 20            | -        | -         | 0           | R/W     | ASCII        |
| 3        | 1714           | 固件版本                  | Firmware version             | 2        | 40            | -        | -         | 0           | R       | ASCII        |
| 4        | 1715           | BMS二维码信息              | BMS serial number (QR code)  | 30       | 42            | -        | -         | 0           | R/W     | ASCII        |
| 5        | 1724           | Pack二维码信息             | Pack serial number (QR code) | 30       | 72            | -        | -         | 0           | R/W     | ASCII        |

Text is read in the order received: the high byte of each register is the first character. Unused bytes are 0x00.

The protocol documents carry the note "fill in the small end first" (内填写小端在前) for this block. The read example below needs no byte swapping. Whether the note applies to writing is not clear, and no write has been verified.

## Example

The `read_input_registers(0x1700, 0x33)` response in the [README](README.md#request-made-by-seplos-software-and-example-response), decoded from its decimal register list:

| **rtuAddress** | **field**          | **value**                              |
|----------------|--------------------|----------------------------------------|
| 1700           | Manufacturer name  | XZH-ElecTech Co.,Ltd                   |
| 170A           | Device name        | BMS16S200A-SP05B                       |
| 1714           | Firmware version   | 13                                     |
| 1715           | BMS serial number  | SP05B2311260061, followed by byte 0x02 |
| 1724           | Pack serial number | empty (all 0x00)                       |

The hex and string lines of that example end the BMS serial number in `63` instead. They do not match the decimal list (last register 12546 = 0x3102).

## Sources

Based on [BMS3.0 Modbus-RTU Protocol.pdf](docu/BMS3.0%20Modbus-RTU%20Protocol.pdf) (V0.1) and checked against the [XZH BMS Modbus-RTU Protocol](https://github.com/syssi/esphome-seplos-bms/blob/main/docs/XZH%20BMS%20Modbus-RTU%20Protocol.md) and its [V0.3 translation](https://github.com/syssi/esphome-seplos-bms/blob/main/docs/XZH%20BMS%20Modbus-RTU%20Protocol%20V0.3.md) in [syssi/esphome-seplos-bms](https://github.com/syssi/esphome-seplos-bms) (Apache License 2.0).
