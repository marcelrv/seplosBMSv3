# SPB table
Network configuration: SNMP, WiFi, MQTT and gyroscope settings

118 (0x76) registers, 0x1900 to 0x1975.

This block appears in V0.3 of the protocol, for the SNMP, WiFi and gyroscope functions of X02 and X03 boards. It is not in the V0.1 PDF in this repository. **Nothing on this page has been verified against a BMS.** The function codes for this block are not listed; the other register blocks are read with 0x04 and written with 0x10.

Writing to this block changes the network settings of the BMS. It holds the WiFi password and MQTT credentials, so take care when sharing a dump of it.

| **"ID"** | **rtuAddress** | **description zh-CN** | **description en-US**     | **byte** | **byteIndex** | **unit** | **scale** | **hasSign** | **R/W** | **datatype** |
|----------|----------------|-----------------------|---------------------------|----------|---------------|----------|-----------|-------------|---------|--------------|
| 1        | 1900           | 发送服务器周期               | Server reporting period   | 2        | 0             | s        | 1         | 0           | R/W     | UINT16       |
| 2        | 1901           | SNMP MAC地址            | SNMP MAC address          | 6        | 2             | -        | -         | 0           | R/W     | HEX          |
| 3        | 1904           | SNMP IPv4地址           | SNMP IPv4 address         | 4        | 8             | -        | -         | 0           | R/W     | HEX          |
| 4        | 1906           | SNMP 子网掩码             | SNMP subnet mask          | 4        | 12            | -        | -         | 0           | R/W     | HEX          |
| 5        | 1908           | SNMP 默认网关             | SNMP default gateway      | 4        | 16            | -        | -         | 0           | R/W     | HEX          |
| 6        | 190A           | SNMP 服务器              | SNMP server               | 4        | 20            | -        | -         | 0           | R/W     | HEX          |
| 7        | 190C           | SNMP DNS地址            | SNMP DNS address          | 4        | 24            | -        | -         | 0           | R/W     | HEX          |
| 8        | 190E           | SNMP远端端口设置            | SNMP remote port          | 2        | 28            | -        | 1         | 0           | R/W     | UINT16       |
| 9        | 190F           | SNMP本地端口设置            | SNMP local port           | 2        | 30            | -        | 1         | 0           | R/W     | UINT16       |
| 10       | 1910           | 倾斜角度告警                | Tilt angle alarm          | 2        | 32            | -        | -         | 0           | R/W     | UINT16       |
| 11       | 1911           | 倾斜角延迟时间               | Tilt angle delay time     | 2        | 34            | -        | -         | 0           | R/W     | UINT16       |
| 12       | 1912           | 陀螺仪超时时间               | Gyroscope timeout         | 2        | 36            | -        | -         | 0           | R/W     | UINT16       |
| 13       | 1913           | 服务器域名                 | Server domain name        | 64       | 38            | -        | -         | 0           | R/W     | ASCII        |
| 14       | 1933           | WiFi名称                | WiFi name (SSID)          | 32       | 102           | -        | -         | 0           | R/W     | ASCII        |
| 15       | 1943           | WiFi密码                | WiFi password             | 32       | 134           | -        | -         | 0           | R/W     | ASCII        |
| 16       | 1953           | 服务器端口设置               | Server port               | 2        | 166           | -        | 1         | 0           | R/W     | UINT16       |
| 17       | 1954           | MQTT Key参数            | MQTT key                  | 32       | 168           | -        | -         | 0           | R/W     | ASCII        |
| 18       | 1964           | MQTT Secret参数         | MQTT secret               | 32       | 200           | -        | -         | 0           | R/W     | ASCII        |
| 19       | 1974           | 服务器地址 (预留)            | Server address (reserved) | 4        | 232           | -        | -         | 0           | R/W     | HEX          |

## Byte order

In the examples in the protocol document, HEX and ASCII fields have the two bytes of each register swapped: swap each pair before reading them. UINT16 values are not swapped. This differs from the [VIA](via.md) block, where text needs no swapping.

| **rtuAddress** | **bytes received** | **value**                     |
|----------------|--------------------|-------------------------------|
| 1900           | 00 3C              | 60 s                          |
| 1901           | 02 01 04 03 06 05  | MAC address 01:02:03:04:05:06 |
| 1904           | A8 C0 05 64        | 192.168.100.5                 |
| 1906           | FF FF 00 FF        | 255.255.255.0                 |
| 190E           | 17 70              | 6000                          |
| 1913           | 65 74 65 6C        | text starting "tele"          |
| 1953           | 07 5B              | 1883                          |

## Sources

Based on the [V0.3 translation](https://github.com/syssi/esphome-seplos-bms/blob/main/docs/XZH%20BMS%20Modbus-RTU%20Protocol%20V0.3.md) and the [Chinese original](https://github.com/syssi/esphome-seplos-bms/blob/main/docs/XZH%20BMS%20Modbus-RTU%20Protocol%20V0.3%20(Chinese).pdf) of Seplos's V0.3 protocol, both in [syssi/esphome-seplos-bms](https://github.com/syssi/esphome-seplos-bms) (Apache License 2.0). The examples come from those documents. The translation reports that Seplos's English edition of V0.3 does not include this block.
