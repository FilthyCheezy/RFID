# RFID Serial Reader for Node-RED

Node-RED flow for reading UHF RFID tags via serial connection.

## Quick Start

1. **Import the fixed flow:** `rfid-flow-fixed.json`
2. **Configure COM port:** Update serial-port node with your port (e.g., COM1, /dev/ttyUSB0)
3. **Deploy and test:** Click "Test Connection" to verify reader responds
4. **Start reading:** Click "Start Reading" and scan your RFID tags

## Files

- **QUICK_FIX.md** - Start here if your RFID isn't detecting tags
- **RFID_TROUBLESHOOTING.md** - Complete troubleshooting guide
- **rfid-flow-fixed.json** - Fixed Node-RED flow with proper binary handling

## Common Issues

### Not detecting tags?
The most common issue is serial port misconfiguration:
- Must use **binary mode** (`bin: "bin"`)
- Must use **timed output** (`out: "time"`)
- Commands must be sent as **Buffer**, not strings

See `QUICK_FIX.md` for step-by-step resolution.

## Supported Readers

This flow is designed for generic Chinese UHF RFID readers using the BB protocol:
- Baud rate: 57600
- Protocol: Binary (BB command format)
- Frequency: UHF (860-960 MHz)

## EPC Format

Reads standard EPC codes (24 hex characters), for example:
```
E28069152000501DFE52A4F3
```
