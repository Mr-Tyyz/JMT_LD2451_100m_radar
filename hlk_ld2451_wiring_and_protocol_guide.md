# HLK-LD2451 Radar Module: Wiring & Serial Data Stream Guide

This guide covers connecting the **HLK-LD2451** radar module to a USB-to-TTL serial converter and interpreting its binary output stream to detect targets.

---

## 1. Hardware Wiring Guide

You only need 4 jumper wires to connect the **HLK-LD2451** radar module to the USB-to-TTL serial converter. The radar module requires a 5V power supply, while its serial data lines operate at 3.3V logic, matching the converter's bottom header.

![HLK-LD2451 radar module](JMT_LD2451.jpg)

![USB-to-serial converter](USB_to_Serial_xconvtr.jpg)

### Wire-Up List

| Radar Module (LD2451) | USB-to-TTL Converter | Notes |
| :--- | :--- | :--- |
| **VIN** | **5V** (left side header) | Needs 5V power (>300mA) |
| **GND** | **GND** | Any GND pin works |
| **TX** | **RXD** (bottom header) | Cross TX to RX |
| **RX** | **TXD** (bottom header) | Cross RX to TX |

![USB-to-serial converter back mount](20261225_174300.jpg)

![USB-to-serial converter front mount](20261225_174310.jpg)

### Pins to Leave Disconnected
* **On the LD2451:** Leave **OT1** and **OT2** unconnected (these are optional 3.3V GPIO status pins).
* **On the USB Converter:** Leave **3.3V**, **RTS**, and **CTS** on the bottom row unconnected. Do **not** power the radar's VIN pin from the converter's 3.3V pin, or it won't boot properly.

### Serial Settings for Testing
Once plugged into your computer, open your serial monitor or Hi-Link radar tool using these default settings:
* **Baud Rate:** `115200`
* **Data Bits / Parity / Stop Bits:** `8N1` (8 data bits, no parity, 1 stop bit)

---

## 2. Interpreting the Serial Data Stream

The HLK-LD2451 outputs a **binary frame protocol** rather than plain human-readable text. You determine whether a target is present by checking the **frame header/footer**, the **payload length**, the **alarm/status byte**, and the **target count**.

### Frame Structure
Every data frame uses 4-byte framing markers with a 2-byte length field (little-endian) in between:
* **Header:** `F4 F3 F2 F1`
* **Length (2 bytes):** Byte count of the payload that follows
* **Payload:** Alarm byte, target count, and per-target records (when targets exist)
* **Footer:** `F8 F7 F6 F5`

### How to Tell a Target Is Present
1. **Payload length / empty frame:** By default, when no target is detected, the module sends only the minimal frame (header, length, footer) with no target records.
2. **Alarm byte:** Indicates whether an approaching/active target alarm condition is triggered (for example, `0x01` in protocol examples for an approaching target).
3. **Target count byte:** Tells you how many targets are packed into the frame (`0` means none; `>= 1` means one or more target records follow).
4. **Target fields (when count > 0):** Each target entry carries **angle**, **distance**, **speed/direction**, and **SNR**:
   * **Angle:** `reported_byte - 0x80` (degrees)
   * **Distance:** Meters
   * **Speed & direction:** Encoded magnitude/direction flag (verify your firmware revision's byte layout before trusting signs)

### Quick Troubleshooting & Sanity Checks
* **Confirm framing in a hex view:** If your terminal prints garbled ASCII, switch to a hex viewer and verify `F4 F3 F2 F1` / `F8 F7 F6 F5` boundaries at `115200 8N1`.
* **Check filter thresholds:** If frames are valid but the target count stays `0`, minimum speed, direction filter (approach vs. away vs. both), or SNR/trigger-count settings may be filtering targets out.
* **Watch for firmware/protocol drift:** Command/ACK frames use `FD FC FB FA` ... `04 03 02 01`, whereas target reports use `F4 F3 F2 F1` ... `F8 F7 F6 F5`. Confirm exact byte offsets against the protocol datasheet for your module's specific firmware version.
