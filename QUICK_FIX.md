# 🔧 QUICK FIX for RFID Not Reading

## Problem
Your RFID reader is connected but not detecting tags when you scan.

## Root Cause
Your Node-RED serial port is configured for **text mode**, but RFID readers send **binary data**.

## 3-Step Fix

### Step 1: Change Serial Port Settings ⚙️

In Node-RED, double-click your "RFID_PORT" configuration node and change:

**FROM:**
```
Output: split on "character"
Binary: false
```

**TO:**
```
Output: after a fixed timeout of "100" ms
Binary: bin
```

Clear the "Split input" field (remove the `\n`).

### Step 2: Fix the Start Command 📤

Your inject node sends `"BB0001000000"` as text. It needs to be binary.

**Option A: Replace inject with function node**

Delete your "Start Reading" inject node and replace with a function node:

```javascript
let buffer = Buffer.from("BB0001000000", 'hex');
msg.payload = buffer;
return msg;
```

**Option B: Import the fixed flow**

Import the file `rfid-flow-fixed.json` from this directory.

### Step 3: Test Connection 🧪

After deploying, click these inject nodes in order:

1. **Test Connection** - If reader responds, connection is working
2. **Start Reading** - Begin scanning for tags
3. Scan your RFID sticker
4. **Stop Reading** - Stop scanning

## Check Debug Output

You should see:
- **RAW Data** showing binary data coming in
- **Catch All Data** showing hex like: `bb0222000e...`
- **Show Tag** showing the parsed EPC when successful

## Still Not Working?

### Check These:

1. **Correct COM Port?**
   - Windows: Device Manager → Ports → Check COM port number
   - Update the serial port config with the correct port

2. **Reader Powered?**
   - Check for LED indicators on the reader
   - Verify USB connection or power supply

3. **Correct Baud Rate?**
   - 57600 is common but check your reader's documentation
   - Try: 115200, 9600, 38400 if 57600 doesn't work

4. **Tag Within Range?**
   - Hold tag 2-10cm from reader antenna
   - Try different positions/orientations

5. **Check Raw Data Node**
   - Is ANY data appearing when you scan?
   - If yes: Parser issue
   - If no: Connection/hardware issue

## Import Fixed Flow

The file `rfid-flow-fixed.json` includes:
- ✓ Correct binary serial port settings
- ✓ Proper hex command conversion
- ✓ Enhanced parser with BB protocol support
- ✓ Three test buttons (Start, Stop, Test Connection)

**To import:**
1. Node-RED menu → Import
2. Select file → Browse to `rfid-flow-fixed.json`
3. Click Import
4. Update the COM port in serial-port config
5. Deploy

## Expected Behavior

When working correctly:
1. Click "Start Reading"
2. Hold RFID tag near reader
3. See hex data in "RAW Data" debug (like: `bb0222000e...`)
4. See parsed EPC in "Show Tag" (like: `E28069152000501DFE52A4F3`)
5. Status shows tag under "Show Tag" node

---

**Need more help?** Check `RFID_TROUBLESHOOTING.md` for detailed diagnostics.
