# RFID Serial Reader Troubleshooting Guide

## Current Issues Identified

Based on your Node-RED flow, here are the problems preventing your RFID reader from working:

### 1. **Incorrect Start Command Format**
Your inject node sends `"BB0001000000"` as a **string**, but RFID readers need **hexadecimal binary data**.

**Fix:** The command should be sent as a Buffer:
- String: `"BB0001000000"` → sends ASCII characters
- Buffer: `0xBB, 0x00, 0x01, 0x00, 0x00, 0x00` → sends actual hex bytes

### 2. **Serial Port Configuration Issues**
Your current settings:
- `out: "char"` - outputs character by character
- `newline: "\\n"` - splits on newline

**Problem:** RFID readers typically send continuous binary data, not line-delimited text.

### 3. **Parser May Not Match Data Format**
Your parser looks for pattern: `E[0-9A-F]{23}` (24 hex chars starting with E)

But depending on the reader, you might receive:
- Binary protocol responses
- Different EPC formats
- Additional framing characters

## Step-by-Step Fixes

### Fix #1: Update Serial Port Configuration

Change the serial port node configuration to:
```json
{
  "serialport": "COM1",
  "serialbaud": "57600",
  "databits": 8,
  "parity": "none",
  "stopbits": 1,
  "bin": "bin",           ← Change from "false" to "bin"
  "out": "time",          ← Change from "char" to "time"
  "newline": "",          ← Clear this
  "waitfor": "",
  "responsetimeout": 100  ← Add shorter timeout for continuous reading
}
```

### Fix #2: Send Proper Hex Command

Replace the inject node payload with a function node that converts hex to buffer:

**Function Node: "Convert Hex to Buffer"**
```javascript
// Convert hex string to Buffer for RFID command
// BB 00 01 00 00 00 is a common "read continuous" command
let hexString = "BB0001000000";
let buffer = Buffer.from(hexString, 'hex');

msg.payload = buffer;
node.warn('Sending command: ' + buffer.toString('hex'));
return msg;
```

### Fix #3: Improved Parser

Replace your current "Parse EPC" function with this enhanced version:

```javascript
// Enhanced RFID Parser
if (!context.buffer) {
    context.buffer = Buffer.alloc(0);
}

let raw = msg.payload;

// Ensure we're working with a Buffer
if (!Buffer.isBuffer(raw)) {
    if (typeof raw === 'string') {
        raw = Buffer.from(raw);
    } else {
        node.warn('Unexpected data type: ' + typeof raw);
        return null;
    }
}

// Accumulate buffer
context.buffer = Buffer.concat([context.buffer, raw]);

node.warn('Received ' + raw.length + ' bytes. Buffer now: ' + context.buffer.length + ' bytes');
node.warn('Buffer HEX: ' + context.buffer.toString('hex'));

// Look for EPC pattern in hex representation
let hexStr = context.buffer.toString('hex').toUpperCase();

// Pattern 1: Look for 24 hex chars starting with E (12 bytes)
let epcMatch = hexStr.match(/E[0-9A-F]{23}/);

if (epcMatch) {
    let epc = epcMatch[0];
    let matchIndex = hexStr.indexOf(epc);
    
    // Remove processed data from buffer
    context.buffer = Buffer.from(hexStr.substring(matchIndex + 48), 'hex');
    
    node.warn('✓ EPC Found: ' + epc);
    
    msg.payload = {
        epc: epc,
        timestamp: new Date().toISOString(),
        raw_hex: raw.toString('hex')
    };
    return msg;
}

// Pattern 2: Check for common protocol responses
// BB 02 ... (response header) or similar
if (hexStr.startsWith('BB02') || hexStr.startsWith('BB01')) {
    node.warn('Protocol response detected: ' + hexStr.substring(0, 20));
}

// Prevent buffer overflow
if (context.buffer.length > 500) {
    node.warn('⚠ Buffer overflow, clearing. Last data: ' + hexStr.substring(0, 50));
    context.buffer = Buffer.alloc(0);
}

return null;
```

## Testing Steps

### Step 1: Check Raw Data
1. Deploy the flow
2. Hold an RFID tag near the reader
3. Check the "RAW Data" debug output
4. **What to look for:**
   - Are you receiving ANY data? (even if it looks wrong)
   - Is it binary (Buffer) or text?
   - Does it appear when you scan?

### Step 2: Verify Command Sent
1. Check the debug console for "Sending command: bb0001000000"
2. If you don't see this, the command isn't being sent correctly

### Step 3: Common RFID Reader Commands

If `BB0001000000` doesn't work, try these alternatives:

**Single Read:**
```
BB 00 22 00 00 22  (Inventory command)
```

**Continuous Read:**
```
BB 00 27 00 03 22  (Real-time inventory)
```

**Stop Reading:**
```
BB 00 28 00 00 28  (Stop inventory)
```

## Hardware Checklist

- [ ] RFID reader powered on (LED indicators?)
- [ ] Correct COM port (use Device Manager on Windows)
- [ ] Correct baud rate (57600 is common, but check your reader's manual)
- [ ] Reader is in the correct mode (some have button/switch for continuous read)
- [ ] Tag frequency matches reader (UHF vs HF vs LF)
- [ ] Tag is within reading distance (typically 1-30cm depending on reader)

## Diagnostic Commands

### Test if reader is responding:
Many readers respond to a "get reader info" command:
```
BB 00 03 00 01 00 04  (Get firmware version)
```

If this returns data, your connection is working!

## Next Steps

1. **First:** Update the serial port to binary mode (`bin: "bin"`)
2. **Second:** Fix the hex command sender
3. **Third:** Watch the "RAW Data" and "Catch All Data" debug outputs
4. **Share:** Post what you see in the debug console here

## Common Reader Models & Settings

| Reader Model | Baud Rate | Command Protocol |
|--------------|-----------|------------------|
| JADAK ThingMagic M6e | 115200 | Binary |
| Alien ALR-9900+ | 115200 | Text (Alien Protocol) |
| Impinj Speedway | 9600 | LLRP/Text |
| Generic Chinese UHF | 57600 | BB protocol (your current) |

Your settings suggest a generic Chinese UHF reader. The BB protocol is correct for these.

## Expected Data Format

For BB protocol readers, a successful tag read typically looks like:

```
BB 02 22 00 0E   [tag data: 12 bytes EPC]   [checksum]
   ^  ^              ^
   |  |              └─ EPC data (E28069152000501DFE52A4F3)
   |  └─ Command response (22)
   └─ Header
```

Look for `BB 02` at the start of responses in your debug output!
