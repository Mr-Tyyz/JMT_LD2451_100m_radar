# JMT LD2451 100 m Radar GUI

A Python desktop utility for connecting to an HLK-LD2451 radar module, viewing detected targets, and configuring radar parameters. This project is derived from the [HLK-LD2451 Radar GUI](https://github.com/mah8050/HLK-LD2451) project and extends the documentation and interface with horizontal and vertical scroll bars.

## Features

- Connect to and disconnect from the radar over a serial (COM) port.
- Visualize detected targets in real time on an X-Y radar view.
- Display up to five targets' X/Y position, speed, distance, and angle.
- Enter and exit configuration mode; read and apply detection and sensitivity settings, including maximum detection distance, direction, minimum speed, detection delay, trigger count, and SNR.
- Restart the radar module remotely.
- Inspect sent and received frames in the communication log.
- Scroll horizontally and vertically through the utility interface.

## Requirements

- Python 3
- `pyserial`
- `tkinter` (typically included with Python)

## Installation

Install the serial dependency:

```bash
python -m pip install pyserial
```

## Usage

1. Connect the HLK-LD2451 module to the computer using a USB-to-serial adapter.
2. From the project directory, start the application with the repository's entry-point script (for the upstream layout, `python main.py`).
3. Select the module's COM port; use **Refresh** if it is not listed, then click **Connect**.
4. View live target data and use the controls to configure the module. Enable/disable configuration mode as needed; target data is sent in normal mode.

## Troubleshooting

- **Connection errors:** Check the selected COM port, cabling, and module power.
- **No target data:** Confirm the module is in normal mode rather than configuration mode.
- **`ModuleNotFoundError`:** Install dependencies with `python -m pip install pyserial`.

## Attribution

The project documentation and baseline feature description are adapted from the upstream [HLK-LD2451 Radar GUI](https://github.com/mah8050/HLK-LD2451), which is licensed under the MIT License. This repository adds its own documentation and horizontal/vertical scrolling changes. See [LICENSE](LICENSE) for the license applicable to this repository.
