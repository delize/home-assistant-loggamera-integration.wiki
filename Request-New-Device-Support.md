# Request New Device Support (End User Guide)

**Have a Loggamera device that isn't working properly in Home Assistant?** This simple guide will help you get support added, even if you're not technical.

## 🎯 What You Need to Know

### Is Your Device Supported?

| Device Shows Up As | Support Level | What to Do |
|-------------------|---------------|------------|
| ✅ **Works perfectly** | Full support | Nothing needed! |
| ⚠️ **Shows as "Unknown Device"** or **sensors say "Unknown"** | Needs mapping | **Request support** (this guide) |
| ❌ **Doesn't appear at all** | Not supported | **Request support** (this guide) |
| 🔧 **Partially works** | Incomplete support | **Request improvement** (this guide) |

## 📝 Simple Support Request Process

### Step 1: Check What You Have

**In Home Assistant:**
1. Go to **Settings** → **Devices & Services**
2. Click on **Loggamera**
3. Look at your devices - write down:
   - Device names that show as "Unknown"
   - Sensors that show as "Unknown" 
   - Devices that are missing entirely

**In Loggamera Portal:**
1. Log into your Loggamera account
2. Note down the names of devices you see there
3. Check what data/sensors each device shows

### Step 2: Create a Support Request

#### Option A: GitHub Issue (Recommended)
1. **Go to**: [GitHub Issues](https://github.com/delize/home-assistant-loggamera-integration/issues)
2. **Click**: "New Issue"
3. **Use the template below** and fill in your information

#### Option B: GitHub Discussion
1. **Go to**: [GitHub Discussions](https://github.com/delize/home-assistant-loggamera-integration/discussions)
2. **Start a new discussion** in "General" category
3. **Use the template below**

### Step 3: Fill Out This Template

```markdown
## Help Request: New Device Support

### My Information
- **Home Assistant Version**: [Go to Settings → System → Info]
- **Integration Version**: [Check in HACS or Settings → Devices & Services → Loggamera]
- **Installation Method**: HACS / Manual / Other

### My Device Information
**Device Name in Loggamera Portal**: [What you see in the Loggamera website]
**Device Name in Home Assistant**: [What shows up in HA, or "doesn't appear"]
**Device Type**: [e.g., electricity meter, water meter, temperature sensor, etc.]

### What's Wrong?
- [ ] Device doesn't appear in Home Assistant at all
- [ ] Device appears but shows as "Unknown Device"
- [ ] Device appears but some sensors show as "Unknown" 
- [ ] Device appears but I'm missing some sensors I see in Loggamera portal
- [ ] Other: [describe the problem]

### What I See in Loggamera Portal
[Describe what sensors/data you can see for this device in the Loggamera website]

### What I Expected in Home Assistant
[Describe what sensors you thought you'd see in Home Assistant]

### Screenshots (Optional but Helpful)
[If possible, attach screenshots of:
- The device in your Loggamera portal
- How it appears (or doesn't) in Home Assistant]

### I Can Help Test
- [ ] Yes, I can test new versions when ready
- [ ] No, just let me know when it's fixed
```

## 🛠️ For Slightly Technical Users

**If you're comfortable with copy-pasting commands**, you can provide extra helpful information:

### Get Your Device Information

**Open Home Assistant's built-in Terminal (if available) or SSH in:**

```bash
# Copy and paste this command (replace YOUR_API_KEY with your actual key)
python3 /config/custom_components/loggamera/tools/test_connection.py YOUR_API_KEY
```

**This command will:**
- Test if your API key works
- Show all your devices and their types
- Identify which ones need support

**Save the output and attach it to your support request** (but first replace your real API key with "YOUR_API_KEY_HERE" for privacy).

### Alternative: Use Home Assistant Add-on Terminal

1. **Install** "Terminal & SSH" add-on from Add-on Store
2. **Open** the Terminal add-on
3. **Run** the command above
4. **Copy** the results to your support request

## 📞 What Happens Next?

### Development Process
1. **Developer reviews** your request (usually within a few days)
2. **Analysis phase** - developer figures out how to support your device
3. **Development** - new device support is coded (1-7 days depending on complexity)
4. **Testing** - you may be asked to test a development version
5. **Release** - support is included in the next integration update

### Timeline Expectations
- **Simple devices** (similar to existing ones): 1-3 days
- **Complex devices** (totally new types): 1-2 weeks
- **Unusual devices** (unique capabilities): Longer, may need more information

### How You Can Help Speed Things Up
- **Provide clear information** about what's wrong
- **Share screenshots** if possible
- **Be available for testing** when asked
- **Respond quickly** to questions from developers

## 🤔 Common Questions

### "I'm not technical - can I still request support?"
**Yes!** Just fill out the template above. Developers are used to working with non-technical users.

### "Do I need to know programming?"
**No!** You just need to describe what's wrong and what you expected to see.

### "Will this cost anything?"
**No!** The integration is free and open source. Device support is added for free.

### "How long does it take?"
**Usually a few days to a week**, depending on how complex your device is.

### "What if my device is really unusual?"
**Still worth asking!** Even if it takes longer, developers are usually interested in supporting new device types.

### "Can I help even if I'm not technical?"
**Yes!** You can:
- Test new versions when ready
- Provide feedback on sensor names and functionality
- Help other users with the same device
- Share screenshots and information

## 🔐 Privacy and Security

### What Information to Share
**Safe to share:**
- Device types and names
- Sensor names and types
- Home Assistant version
- Integration version
- Screenshots of device lists

**Don't share:**
- Your actual API key (replace with "YOUR_API_KEY_HERE")
- Personal device names with your address
- Specific energy usage numbers
- Organization names if they include personal info

### Sanitizing Your Information
**Before sharing diagnostic output:**
1. Replace your API key: `s/your-real-api-key/YOUR_API_KEY_HERE/g`
2. Replace device IDs: `s/12345678/DEVICE_ID_HERE/g`
3. Replace personal names: Change "John's House Meter" to "House Meter"

## 📋 Device Support Examples

### Example 1: Missing Water Meter
```markdown
**Device Name in Loggamera Portal**: Water Meter - Kitchen
**Device Name in Home Assistant**: Doesn't appear
**Device Type**: Water consumption meter
**Problem**: Device doesn't show up in Home Assistant at all
**Expected**: Should show water usage sensors
```

### Example 2: Unknown Sensors
```markdown
**Device Name in Loggamera Portal**: Smart Thermostat
**Device Name in Home Assistant**: Device 12345
**Device Type**: Temperature and heating control
**Problem**: Shows as "Unknown Device" with sensors named "Unknown"
**Expected**: Should show temperature, humidity, heating status sensors
```

### Example 3: Partial Support
```markdown
**Device Name in Loggamera Portal**: Solar Panel Monitor
**Device Name in Home Assistant**: Solar Panel Monitor (works)
**Device Type**: Solar energy production
**Problem**: Only shows total energy, missing current power and voltage sensors
**Expected**: Should show current power production and voltage like in Loggamera portal
```

## 🎉 Success Stories

**Many users have successfully requested device support:**
- HeatMeter devices (heating systems)
- ChargingStation devices (EV charging)
- Various PowerMeter types
- Custom water meters
- Industrial sensors

**Your device can be next!** The developers are very responsive to support requests.

---

**Remember**: Even if you're not technical, your device information is valuable and helps improve the integration for everyone!