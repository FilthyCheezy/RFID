# RFID Flow Diagram

## Fixed Flow Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        CONTROL BUTTONS                           │
├─────────────────────────────────────────────────────────────────┤
│  [Test Connection] → Get Firmware                               │
│  [Start Reading]   → Start Inventory (BB 00 01 00 00 00)        │
│  [Stop Reading]    → Stop Inventory (BB 00 02 00 00 02)         │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
         ┌──────────────┐
         │ Hex Converter│  Converts hex string to Buffer
         │  Function    │  "BB0001000000" → <Buffer bb 00 01 00 00 00>
         └──────┬───────┘
                │
                ▼
         ┌──────────────┐
         │ Serial Out   │  Sends binary command to reader
         │   (COM1)     │
         └──────────────┘
                │
                │ (Serial Communication)
                │
                ▼
         ┌──────────────┐
         │ RFID Reader  │  Hardware device
         │   (57600)    │  Scans tags and responds
         └──────┬───────┘
                │
                │ (Binary response: BB 02 22 00 0E [EPC] [checksum])
                │
                ▼
         ┌──────────────┐
         │  Serial In   │  Receives binary data
         │   (COM1)     │  Output: time-based, binary mode
         └──────┬───────┘
                │
                ├──────────────────────────┬─────────────────────┐
                │                          │                     │
                ▼                          ▼                     ▼
         ┌────────────┐           ┌──────────────┐      ┌──────────────┐
         │ RAW Data   │           │ Catch All    │      │ Parse EPC    │
         │   Debug    │           │    Data      │      │   Enhanced   │
         └────────────┘           │   Function   │      │   Function   │
                                  └──────────────┘      └──────┬───────┘
                                                                │
                                                                │ (Only when
                                                                │  complete EPC
                                                                │  detected)
                                                                ▼
                                                         ┌──────────────┐
                                                         │  Show Tag    │
                                                         │    Debug     │
                                                         │   + Status   │
                                                         └──────────────┘
```

## Data Flow Example

### 1. Sending Start Command

```
User clicks "Start Reading"
   ↓
Function converts "BB0001000000" string to Buffer
   ↓
Binary sent: [0xBB, 0x00, 0x01, 0x00, 0x00, 0x00]
   ↓
Reader receives and starts scanning
```

### 2. Tag Detected

```
Reader detects tag
   ↓
Reader sends response: BB 02 22 00 0E E2 80 69 15 20 00 50 1D FE 52 A4 F3 [checksum]
   ↓
Serial In receives as Buffer
   ↓
Split to three debug/processing nodes
```

### 3. Parsing Response

```
Parse EPC Function receives Buffer:
   ↓
Check for BB protocol header
   ↓
Extract bytes 5-16 (12 bytes = EPC)
   ↓
Convert to hex string: "E28069152000501DFE52A4F3"
   ↓
Output structured data:
{
  epc: "E28069152000501DFE52A4F3",
  timestamp: "2025-12-12T...",
  protocol: "BB",
  raw_response: "bb0222000e..."
}
   ↓
Display in "Show Tag" debug node
```

## BB Protocol Response Format

```
Byte 0:      BB        (Header)
Byte 1:      02        (Response indicator)
Byte 2:      22        (Command ID - Inventory)
Byte 3:      00        (Status - success)
Byte 4:      0E        (Data length - 14 bytes)
Bytes 5-16:  [EPC]     (12 bytes of EPC data)
Byte 17:     [CHKSUM]  (Checksum)
```

## Key Differences from Original Flow

| Component | Original (Broken) | Fixed |
|-----------|------------------|-------|
| **Serial Port - Output** | char (character by character) | time (buffered with 100ms timeout) |
| **Serial Port - Binary** | false (text mode) | bin (binary mode) |
| **Serial Port - Newline** | \n (splits on newline) | "" (empty, no splitting) |
| **Command Send** | String "BB0001000000" | Buffer <0xBB, 0x00, ...> |
| **Parser** | String accumulation | Buffer accumulation + protocol parsing |
| **EPC Detection** | Pattern match only | BB protocol + fallback pattern |

## Debug Output Interpretation

### When Working Correctly:

**RAW Data Debug:**
```javascript
msg: {
  payload: <Buffer bb 02 22 00 0e e2 80 69 15 20 00 50 1d fe 52 a4 f3 xx>,
  port: "COM1"
}
```

**Catch All Data Console:**
```
=== DATA RECEIVED ===
Type: object
Is Buffer: true
Buffer length: 18
Buffer hex: bb0222000ee28069152000501dfe52a4f3xx
BB Protocol response detected!
```

**Show Tag Output:**
```javascript
{
  epc: "E28069152000501DFE52A4F3",
  timestamp: "2025-12-12T10:30:45.123Z",
  protocol: "BB",
  raw_response: "bb0222000ee28069152000501dfe52a4f3xx"
}
```

### When NOT Working:

**No data at all:**
- Check COM port configuration
- Check reader power
- Check physical connection

**Data but no EPC parsed:**
- Check "Catch All Data" console output
- Verify data format matches BB protocol
- Tag might not be in range or compatible frequency

**Random characters:**
- Wrong baud rate
- Reader in text mode instead of binary
- Interference or connection issues
