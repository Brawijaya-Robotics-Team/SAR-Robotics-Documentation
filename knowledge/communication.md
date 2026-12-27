# Communication between boards

| Link | Format | Era | Evidence |
|---|---|---|---|
| Sensor boards → main controller | UART | 2019–2024 | `BW-research-2020/Tracer` |
| Jetson → STM32, binary | UART4, 115200: `0x3C 0x3E` + x (4 bytes) + y (4 bytes), big-endian | 2024 | `MEIRO-research-2024/BW_Library/bw_jetson_coms.c` |
| Jetson → STM32, text | UART, 115200 | 2025 | `STM32-serial-communication-to-jetson-nano-v1/Core/Src/jetson_com.c` |
| Jetson ↔ STM32, SPI | Binary frame with checksum | 2026 test | `ws:Test-SPI-w-Jetson`, `local:KRSRI 2026/Software/JETSON/Test SPI w Jetson` |

## Text frame

```text
START_FRAME
korban1,<x>,<y>,<confidence>
korban2,<x>,<y>,<confidence>
END_FRAME
```

The Jetson sends on `/dev/ttyTHS1`; the STM32 reads line by line.

## SPI frame

```text
0xAA 0x55 | type (1) | length (1) | payload (N) | CRC-8 (1)
```

CRC-8 (polynomial 0x07) covers type, length and payload. Message types include distance and detection data.

## Correction to an older description

The README of the serial communication repository describes **COBS framing and CRC-8** with measured packet loss and latency. The code studied uses the plain text frame above, with **no COBS and no checksum**. Do not rely on error detection in that link, and treat its performance table as unconfirmed.
