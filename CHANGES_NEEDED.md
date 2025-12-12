# Changes Needed to Fix Your RFID Flow

## Overview
Your RFID reader can connect, but doesn't detect tags because of **text vs binary mode mismatch**.

---

## Change #1: Serial Port Configuration ⚠️ CRITICAL

### Location: Serial Port Config Node (e1299e27717478a3)

### Current (Broken):
```json
{
  "bin": "false",
  "out": "char",
  "newline": "\\n",
  "responsetimeout": 10000
}
```

### Change To (Fixed):
```json
{
  "bin": "bin",
  "out": "time",
  "newline": "",
  "responsetimeout": 100
}
```

### Why:
- **`bin: "bin"`** - RFID data is binary (0xBB, 0x02, etc.), not text
- **`out: "time"`** - Collect data for 100ms then output (better for protocol packets)
- **`newline: ""`** - Binary data doesn't have newlines, don't split on them
- **`responsetimeout: 100`** - Faster response for continuous reading

### How to Change:
1. Double-click any serial node (Serial In or Serial Out)
2. Click pencil icon next to "Serial Port"
3. Update the 4 fields above
4. Click "Update" then "Done"
5. Deploy

---

## Change #2: Start Command Sender ⚠️ CRITICAL

### Location: "Start Reading" Inject Node (b9a9a4c2698d12e8)

### Current (Broken):
```json
{
  "name": "Start Reading",
  "payload": "BB0001000000",
  "payloadType": "str"
}
```

This sends the ASCII characters `'B'`, `'B'`, `'0'`, `'0'`, `'1'`... (12 bytes of text)

### Change To: Add Function Node

**Replace the inject node with:**

1. **Inject node** (trigger only):
   ```json
   {
     "name": "Start Reading",
     "payload": "",
     "payloadType": "date",
     "once": true
   }
   ```

2. **Function node** (new, insert between inject and serial out):
   ```javascript
   // Name: "Convert Hex Command"
   let hexString = "BB0001000000";
   let buffer = Buffer.from(hexString, 'hex');
   
   msg.payload = buffer;
   node.warn('Sending START command: ' + buffer.toString('hex'));
   return msg;
   ```

This sends actual binary bytes: `[0xBB, 0x00, 0x01, 0x00, 0x00, 0x00]` (6 bytes of binary)

### Why:
The reader expects binary commands, not ASCII text. `"BB"` as text is bytes `[0x42, 0x42]` (ASCII 'B'), but you need `[0xBB]` (hex value).

---

## Change #3: Enhanced Parser (Recommended)

### Location: "Parse EPC" Function Node (bd2709a84a1571e0)

Your current parser expects string data and accumulates characters. With binary mode, it needs to handle Buffers.

### Add to Top of Your Function:
```javascript
// Ensure we're working with a Buffer
if (!Buffer.isBuffer(raw)) {
    if (typeof raw === 'string') {
        raw = Buffer.from(raw, 'utf8');
    }
}
```

### Better: Replace Entire Function

See the enhanced parser in `rfid-flow-fixed.json` that:
- ✓ Handles binary buffers correctly
- ✓ Parses BB protocol responses
- ✓ Falls back to pattern matching
- ✓ Provides better debugging

---

## Optional: Add Stop and Test Buttons

### Stop Reading Button

**Inject Node:**
```json
{
  "name": "Stop Reading"
}
```

**Function Node:**
```javascript
let hexString = "BB00020000020";
let buffer = Buffer.from(hexString, 'hex');
msg.payload = buffer;
node.warn('Sending STOP command');
return msg;
```

### Test Connection Button

**Function Node:**
```javascript
let hexString = "BB00030001000";
let buffer = Buffer.from(hexString, 'hex');
msg.payload = buffer;
node.warn('Testing connection...');
return msg;
```

This sends "Get Firmware Version" to verify the reader responds.

---

## Quick Implementation Options

### Option A: Manual Changes (5 minutes)
1. Edit serial port config (4 settings)
2. Add function node before serial out
3. Update parser to handle buffers
4. Deploy and test

### Option B: Import Fixed Flow (1 minute)
1. Menu → Import → Select `rfid-flow-fixed.json`
2. Update COM port number
3. Deploy and test

---

## Testing After Changes

### Step 1: Deploy Changes

### Step 2: Click "Test Connection"
- **Expected:** Debug output shows response like `bb 02 03 ...`
- **If no response:** Check COM port and hardware connection

### Step 3: Click "Start Reading"
- **Expected:** Debug output shows "Sending START command: bb0001000000"

### Step 4: Scan RFID Tag
- **Expected:** 
  - "RAW Data" shows binary buffer
  - "Catch All Data" shows hex like `bb0222000e...`
  - "Show Tag" displays EPC like `E28069152000501DFE52A4F3`

### Step 5: Click "Stop Reading"
- **Expected:** Tag reads stop appearing

---

## Comparison: Text vs Binary Mode

### What Your Reader Sends (Binary):
```
[0xBB, 0x02, 0x22, 0x00, 0x0E, 0xE2, 0x80, 0x69, ...]
```

### What You Receive in TEXT Mode (broken):
```
"»♥\"\u000eâ€i..." (garbled, wrong interpretation)
```

### What You Receive in BINARY Mode (fixed):
```
<Buffer bb 02 22 00 0e e2 80 69 ...> (correct!)
```

---

## Verification Checklist

After making changes, verify:

- [ ] Serial port shows `bin: "bin"` (not "false")
- [ ] Serial port shows `out: "time"` (not "char")
- [ ] Function node converts hex string to Buffer
- [ ] "Sending START command" appears in debug
- [ ] Raw data shows `<Buffer ...>` not strings
- [ ] Scanning tag produces output in "Show Tag"

---

## Still Having Issues?

1. **Check COM Port**: Device Manager (Windows) or `ls /dev/tty*` (Linux)
2. **Try Different Baud Rates**: 115200, 38400, 9600
3. **Check Reader Power**: Look for LED indicators
4. **Verify Tag Frequency**: Must match reader (UHF vs HF)
5. **Check Debug Output**: Look at "Catch All Data" console logs

See `RFID_TROUBLESHOOTING.md` for detailed diagnostics.
