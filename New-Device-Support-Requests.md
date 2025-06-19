# New Device Support Requests

This guide explains how to request support for new Loggamera devices and what information to provide to help developers add proper sensor mappings to the integration.

## 🚀 Quick Start - New Device Request

**Have a new device that isn't fully supported?** Follow these steps:

1. **[Run diagnostic tools](#step-1-run-diagnostic-tools)** to gather device information
2. **[Create GitHub issue](#step-2-create-github-issue)** with device support request template
3. **[Provide diagnostic output](#step-3-provide-diagnostic-output)** with sanitized data
4. **[Share device specifications](#step-4-share-device-specifications)** if available

## 📋 Device Support Status

### Current Support Levels

| Support Level | Description | What Works | What's Missing |
|---------------|-------------|------------|----------------|
| **✅ Full Support** | Complete sensor mappings | All sensors mapped with proper names, units, device classes | Nothing |
| **⚠️ Partial Support** | Basic functionality works | Generic sensors created, basic functionality | Proper sensor names, specific device classes |
| **❌ No Support** | Device not recognized | May appear as generic device | All sensor mappings, device-specific features |

### Currently Supported Devices

| Device Type | Support Level | Standard Sensors | RawData Sensors | Notes |
|-------------|---------------|------------------|------------------|-------|
| **PowerMeter** | ✅ Full | 4 sensors | 10+ sensors | Energy dashboard compatible |
| **RoomSensor** | ✅ Full | 2 sensors | 4+ sensors | Temperature/humidity |
| **WaterMeter** | ✅ Full | 2 sensors | 3+ sensors | Water consumption |
| **HeatMeter** | ✅ Full | 0 sensors | 7 sensors | RawData only (no dedicated endpoint) |
| **HeatPump** | ✅ Full | 5+ sensors | Additional detailed | Climate monitoring |
| **ChargingStation** | ✅ Full | 0 sensors | 10+ sensors | EV charging (RawData only) |
| **CoolingUnit** | ⚠️ Partial | Basic support | Device-specific | Needs more device samples |

## 🔍 Step 1: Run Diagnostic Tools

**Before requesting new device support, run these diagnostic tools to gather comprehensive device information:**

### Essential Diagnostic Commands

```bash
# 1. Primary diagnostic (always run first)
python tools/loggamera_diagnostic.py YOUR_API_KEY --verbose > diagnostic_output.txt 2>&1

# 2. Complete infrastructure mapping (essential for new devices)
python tools/organization_mapper.py YOUR_API_KEY --format json > organization_mapping.json 2>&1

# 3. Comprehensive sensor discovery (finds all possible sensors)
python tools/comprehensive_sensor_discovery.py > sensor_discovery.json 2>&1

# 4. Sensor mapping validation (identifies unmapped sensors)
python tools/validate_sensor_mappings.py > mapping_validation.txt 2>&1
```

### Device-Specific Testing

```bash
# If you know your device ID, test specific endpoints
python tools/loggamera_api_explorer.py YOUR_API_KEY RawData --device-id YOUR_DEVICE_ID --verbose
python tools/loggamera_api_explorer.py YOUR_API_KEY GenericDevice --device-id YOUR_DEVICE_ID --verbose

# Test all possible endpoints for your device
python tools/loggamera_api_explorer.py YOUR_API_KEY PowerMeter --device-id YOUR_DEVICE_ID
python tools/loggamera_api_explorer.py YOUR_API_KEY RoomSensor --device-id YOUR_DEVICE_ID
python tools/loggamera_api_explorer.py YOUR_API_KEY WaterMeter --device-id YOUR_DEVICE_ID
# ... continue with other endpoints
```

## 📝 Step 2: Create GitHub Issue

### Issue Template for New Device Support

```markdown
## New Device Support Request

### Device Information
- **Device Type**: [e.g., PowerMeter, RoomSensor, CustomDevice]
- **Device Model**: [Manufacturer model number if known]
- **Device Purpose**: [What this device monitors/controls]
- **Loggamera Device Class**: [From diagnostic output]

### Current Status
- [ ] Device appears in Home Assistant but with generic sensors
- [ ] Device appears but sensors show as "Unknown"
- [ ] Device doesn't appear in Home Assistant at all
- [ ] Device appears but some sensors are missing

### Expected Functionality
[Describe what sensors/capabilities you expect this device to have]

### Diagnostic Information
[Attach the diagnostic files from Step 1]

### Additional Context
[Any additional information about the device, its capabilities, or specific issues]
```

### GitHub Issue Creation

1. **Go to**: [GitHub Issues](https://github.com/delize/home-assistant-loggamera-integration/issues)
2. **Click**: "New Issue"
3. **Select**: "New Device Support Request" template (or create custom)
4. **Fill out**: All sections with your device information
5. **Attach**: Diagnostic output files (sanitized)

## 📊 Step 3: Provide Diagnostic Output

### Required Diagnostic Files

#### 1. Primary Diagnostic Output
```bash
python tools/loggamera_diagnostic.py YOUR_API_KEY --verbose > diagnostic_output.txt 2>&1
```
**Contains**:
- Complete device discovery across all organizations
- Endpoint availability testing for your device
- System information and connectivity status
- Error analysis and recommendations

#### 2. Organization Infrastructure Mapping
```bash
python tools/organization_mapper.py YOUR_API_KEY --format json > organization_mapping.json 2>&1
```
**Contains**:
- Complete device inventory with sensor counts
- Endpoint coverage matrix by device type
- Sensor mapping statistics
- Your new device's position in the infrastructure

#### 3. Comprehensive Sensor Discovery
```bash
python tools/comprehensive_sensor_discovery.py > sensor_discovery.json 2>&1
```
**Contains**:
- Tests ALL possible endpoints against ALL devices
- Discovers every available sensor for your device
- Raw API responses for analysis

#### 4. Sensor Mapping Validation
```bash
python tools/validate_sensor_mappings.py > mapping_validation.txt 2>&1
```
**Contains**:
- Identifies which sensors are unmapped
- Provides device class recommendations
- Coverage analysis for your device type

### Optional but Helpful

#### 5. Device-Specific API Responses
```bash
# Get raw API responses for your specific device
python tools/loggamera_api_explorer.py YOUR_API_KEY RawData --device-id YOUR_DEVICE_ID --verbose > device_rawdata.json 2>&1
python tools/loggamera_api_explorer.py YOUR_API_KEY GenericDevice --device-id YOUR_DEVICE_ID --verbose > device_generic.json 2>&1
```

#### 6. Update Monitoring (for data frequency analysis)
```bash
# Monitor your device for update patterns (run for a few hours)
python tools/monitor_powermeter_updates.py --api-key YOUR_API_KEY --device-id YOUR_DEVICE_ID --duration 4 > device_updates.log 2>&1
```

### 🔒 Sanitizing Diagnostic Output

**⚠️ IMPORTANT**: Remove sensitive information before sharing:

```bash
# Sanitize API keys and organization IDs
sed -e 's/your-actual-api-key/YOUR_API_KEY_HERE/g' \
    -e 's/12345678/YOUR_ORG_ID_HERE/g' \
    -e 's/87654321/YOUR_DEVICE_ID_HERE/g' \
    diagnostic_output.txt > sanitized_diagnostic.txt

# Or use this one-liner for all files
for file in *.txt *.json *.log; do
    sed -e 's/your-actual-api-key/YOUR_API_KEY_HERE/g' \
        -e 's/[0-9]\{8,\}/DEVICE_ID_HERE/g' \
        "$file" > "sanitized_$file"
done
```

**What to replace**:
- API keys: `YOUR_API_KEY_HERE`
- Organization IDs: `YOUR_ORG_ID_HERE` 
- Device IDs: `YOUR_DEVICE_ID_HERE`
- Device names: `YOUR_DEVICE_NAME`
- Specific locations: `YOUR_LOCATION`

## 📋 Step 4: Share Device Specifications

### Device Documentation (if available)

If you have access to device documentation, please provide:

- **Manufacturer specifications**
- **Supported measurements/sensors**
- **Units of measurement**
- **Communication protocols**
- **Device capabilities list**

### Loggamera Portal Information

From your Loggamera portal, provide:
- **Device type as shown in portal**
- **Available data points/sensors**
- **Device status and health information**
- **Historical data patterns**

### Expected Sensor Information

Help developers understand what sensors should be created:

```markdown
### Expected Sensors for [Device Type]

| Sensor Name | Expected Unit | Purpose | Priority |
|-------------|---------------|---------|----------|
| Energy Consumption | kWh | Track energy usage | High |
| Current Power | W | Real-time power | High |
| Temperature | °C | Device temperature | Medium |
| Status | - | Device health | Medium |
```

## 🔍 What Developers Need for Sensor Mapping

### API Response Analysis

Developers need to analyze your device's API responses to create proper sensor mappings:

#### Standard Endpoint Response Structure
```json
{
  "Data": {
    "Values": [
      {
        "Name": "PowerInkW",
        "Value": 2.5,
        "UnitType": "kW",
        "ValueType": "DECIMAL",
        "ClearTextName": "Power"
      }
    ],
    "LogDateTimeUtc": "2025-01-19T10:30:00Z"
  },
  "Error": null
}
```

#### RawData Endpoint Response Structure
```json
{
  "Data": {
    "Values": [
      {
        "Name": "544310",  # Numeric sensor ID
        "Value": 1234.5,
        "UnitType": "kWh",
        "ValueType": "DECIMAL",
        "ClearTextName": "Total Energy"
      }
    ]
  }
}
```

### Sensor Mapping Creation Process

#### 1. Analyze API Responses
```python
# Developers examine your diagnostic output to identify:
- Available sensors and their numeric IDs
- Units of measurement
- Value types and ranges  
- Clear text names (if available)
- Update frequencies
```

#### 2. Create Device-Specific Mappings
```python
# Example mapping creation for new device type
NEW_DEVICE_RAWDATA_MAPPINGS = {
    "sensor_id_1": {
        "name": "Primary Sensor",
        "unit": "unit_type",
        "device_class": "appropriate_ha_class",
        "clear_name": "User Friendly Name"
    },
    "sensor_id_2": {
        "name": "Secondary Sensor", 
        "unit": "unit_type",
        "device_class": "appropriate_ha_class",
        "clear_name": "User Friendly Name"
    }
}
```

#### 3. Add Home Assistant Integration
```python
# Proper device class assignment for HA integration
DEVICE_CLASS_MAPPING = {
    "energy_sensor": "energy",
    "power_sensor": "power", 
    "temperature_sensor": "temperature",
    "flow_sensor": "volume_flow_rate"
}
```

## 🧪 Testing New Device Support

### Development Testing Process

Once developers create initial support:

#### 1. Test Basic Functionality
```bash
# Test device discovery and sensor creation
python tools/loggamera_diagnostic.py YOUR_API_KEY --verbose

# Verify sensor mappings
python tools/validate_sensor_mappings.py
```

#### 2. Validate Sensor Accuracy
```bash
# Test organization mapping with new device
python tools/organization_mapper.py YOUR_API_KEY --format json

# Monitor sensor updates
python tools/monitor_powermeter_updates.py --api-key YOUR_API_KEY --device-id YOUR_DEVICE_ID --duration 2
```

#### 3. Home Assistant Integration Testing
- Install development version in Home Assistant
- Verify sensors appear with correct names and units
- Test device classes and state classes
- Validate dashboard integration

### User Testing and Feedback

**You can help test new device support:**

1. **Install development version** when available
2. **Test sensor functionality** in Home Assistant
3. **Verify sensor names and units** are correct
4. **Report any issues** or missing sensors
5. **Provide feedback** on sensor usefulness

## 📈 Device Support Development Timeline

### Typical Development Process

| Phase | Duration | Activities |
|-------|----------|------------|
| **Analysis** | 1-3 days | Analyze diagnostic output, identify sensors |
| **Mapping Creation** | 1-2 days | Create sensor mappings and device classes |
| **Integration** | 1-2 days | Add to integration code and test |
| **Testing** | 2-5 days | Community testing and feedback |
| **Release** | Variable | Include in next integration release |

### Factors Affecting Timeline

**Faster development**:
- Clear diagnostic output provided
- Well-documented device specifications  
- Similar devices already supported
- Standard API response formats

**Slower development**:
- Incomplete diagnostic information
- Unique device capabilities
- Non-standard API responses
- Complex sensor relationships

## 🔧 Advanced: Custom Device Support

### Temporary Custom Mappings

While waiting for official support, advanced users can create temporary custom mappings:

#### 1. Identify Sensor IDs
```bash
# Find your device's sensor IDs from RawData
python tools/loggamera_api_explorer.py YOUR_API_KEY RawData --device-id YOUR_DEVICE_ID --verbose
```

#### 2. Create Custom Mapping (Advanced)
```python
# Add to custom_components/loggamera/sensor.py (temporary)
CUSTOM_DEVICE_MAPPINGS = {
    "your_sensor_id": {
        "name": "Custom Sensor Name",
        "unit": "custom_unit",
        "device_class": "energy",  # appropriate HA device class
        "clear_name": "Display Name"
    }
}
```

**⚠️ Warning**: Custom modifications will be overwritten on integration updates.

### Contributing Device Mappings

Advanced developers can contribute device mappings directly:

#### 1. Fork Repository
```bash
git clone https://github.com/delize/home-assistant-loggamera-integration.git
cd home-assistant-loggamera-integration
git checkout -b feature/add-new-device-support
```

#### 2. Add Device Mappings
- Edit `custom_components/loggamera/sensor.py`
- Add device-specific mapping dictionaries
- Update sensor creation logic if needed

#### 3. Test and Submit PR
```bash
# Test your changes
python tools/validate_sensor_mappings.py

# Submit pull request
git add .
git commit -m "feat: Add support for NewDevice sensors"
git push origin feature/add-new-device-support
```

## 📞 Getting Help

### Where to Get Support

1. **GitHub Discussions**: General questions about device support
2. **GitHub Issues**: Specific device support requests  
3. **Documentation**: Check existing device support patterns
4. **Diagnostic Tools**: Use tools to gather required information

### Community Support

- **Share diagnostic output** (sanitized) in discussions
- **Help test** new device support for others
- **Document** your device's capabilities and sensors
- **Provide feedback** on sensor accuracy and usefulness

---

**Remember**: The more detailed information you provide, the faster and more accurate the device support implementation will be!