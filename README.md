# PyPCR1000 - Python 3 Edition

Python-based radio control software for the Icom PCR-1000 radio receiver, updated for Python 3 compatibility.

## About

This is a modernized version of the original PyPCR1000 radio control program, migrated from Python 2 to Python 3. The software provides a graphical user interface for controlling the Icom PCR-1000 radio receiver via serial connection.

## History

- **Original Author**: James C. Ahlstrom - Created the original PyPCR1000 software
- **GitHub Repository**: [emf/pcr1000](https://github.com/emf/pcr1000) by Erik Fichtner - Brought James Ahlstrom's work to GitHub
- **This Version**: Updated for Python 3 compatibility with fixes for modern pyserial and Linux USB-to-serial adapters

## Features

- Full GUI control of PCR-1000 radio (100kHz to 1.3GHz)
- Volume, squelch, and IF shift knobs
- Multiple reception modes: LSB, CW, USB, AM, nFM, wFM
- Adjustable IF bandwidth filters
- Band scope visualization
- Memory buttons (M0-M9)
- Station scanning (band scan & memory scan)
- DTMF tone detection
- Station logging to CSV
- Configurable band definitions

## Requirements

- Python 3.x
- pyserial >= 3.0
- tkinter (included with Python)
- Icom PCR-1000 radio receiver
- Serial cable (DB-9) or USB-to-serial adapter

## Installation

1. Clone or download this repository
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

Run the application:
```bash
python3 PyPCR1000.py
```

### Linux USB-to-Serial Adapter Notes

When using USB-to-serial adapters (especially Prolific chipsets), you may need to:

1. In the Serial Port Setup dialog, select "Name:" instead of numbered ports
2. Enter your device path (e.g., `/dev/ttyUSB0`, `/dev/ttyACM0`)
3. Ensure your user has permission to access the serial port:
   ```bash
   sudo usermod -a -G dialout $USER
   ```
   Then log out and back in for changes to take effect.

## Configuration

- `PyPCR1000.ini` - Application settings (serial port, volume, squelch)
- `Amateur.bands` - Amateur radio band definitions
- `Stations.csv` - Pre-programmed stations

## License

GNU General Public License (GPL)

**IMPORTANT: NO WARRANTY AT ALL. USE AT YOUR OWN RISK.**

## Python 3 Migration Details

This version has been updated from Python 2 to Python 3 with following changes:

- Updated Tkinter imports for Python 3
- Fixed pyserial API changes (isOpen→is_open, etc.)
- Changed division operator (/) to floor division (//) for integer operations
- Fixed string and dictionary method usage
- Added USB-to-serial adapter compatibility for Linux
- Modernized syntax and type handling
