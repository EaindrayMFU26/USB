# USB virtual COM port (CDC) echo

Makes the STM32 appear as a USB serial port and sends every received packet straight back.

| | |
|---|---|
| MCU | STM32F429ZI (CubeMX board STM32F429I-DISC1), 72 MHz |
| USB | USB OTG FS in device mode, CDC class, on PA11 (D−), PA12 (D+), PA9 (VBUS) |
| Tools | STM32CubeIDE, CubeMX 6.14, STM32Cube FW_F4 1.28.2 |

## How it works

- CubeMX generates the USB device stack (`USB_DEVICE/`). Its receive handler, `CDC_Receive_FS()` in
  `USB_DEVICE/App/usbd_cdc_if.c`, calls `USB_RECEIVE_CALLBACK(buf, len)`.
- `main.c` overrides that weak callback with one that calls `CDC_Transmit_FS(buf, len)`, so whatever a terminal
  sends comes back.
- The PLL gives 72 MHz for the core and exactly 48 MHz for USB (HSE 8 MHz, M 4, N 72, Q 3).
- The device reports "Rom Dynamics" as its manufacturer string.

## Run it

1. In STM32CubeIDE: File › Import › Existing Projects into Workspace, and select this folder.
2. Build, flash, and connect PA11/PA12 to a USB port. On the STM32F429I-DISC1 the micro-USB user connector is
   wired to USB OTG HS (PB14/PB15), so PA11/PA12 need their own USB connection.
3. Open the new COM port in any serial terminal: whatever you type is echoed back.
