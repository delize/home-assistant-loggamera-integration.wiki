# Device Support Guide

This guide provides detailed information about supported Loggamera devices and their sensors in Home Assistant.

## 🏠 Supported Device Types

| Device Type | Primary Endpoint | RawData Support | Sensors | Status |
|-------------|------------------|-----------------|---------|--------|
| **[PowerMeter](#powermeter-electricity-meters)** | ✅ PowerMeter | ✅ Yes | 4 standard + 10+ detailed | ✅ Full Support |
| **[RoomSensor](#roomsensor-temperature-and-humidity)** | ✅ RoomSensor | ✅ Yes | 2 standard + 4+ detailed | ✅ Full Support |
| **[WaterMeter](#watermeter-water-consumption)** | ✅ WaterMeter | ✅ Yes | 2 standard + 3+ detailed | ✅ Full Support |
| **[HeatMeter](#heatmeter-heating-system-monitoring)** | ❌ No endpoint | ✅ RawData only | 7 via RawData | ✅ Full Support |
| **[HeatPump](#heatpump-heat-pump-systems)** | ✅ HeatPump | ✅ Yes | 5+ standard + detailed | ✅ Full Support |
| **[CoolingUnit](#coolingunit-cooling-systems)** | ✅ CoolingUnit | ✅ Yes | Device-specific | ⚠️ Basic Support |
| **[ChargingStation](#chargingstation-ev-charging)** | ❌ No endpoint | ✅ RawData only | 10+ via RawData | ✅ Full Support |
| **[Organization](#organization-sensors)** | ✅ Organizations | ❌ N/A | 6 management sensors | ✅ Full Support |

## ⚡ PowerMeter (Electricity Meters)

**Primary Use**: Energy monitoring and consumption tracking
**Home Assistant Integration**: Energy dashboard compatible

### Standard Sensors (Enabled by Default)
| Sensor | Unit | Device Class | Purpose |
|--------|------|--------------|---------|
| **Total Energy Consumption** | kWh | `energy` | Cumulative energy consumed |
| **Current Power Consumption** | kW | `power` | Real-time power usage |
| **Alarm Status** | - | `problem` | Device alarm state |
| **Alarm Context** | - | - | Descriptive alarm information |

### Detailed RawData Sensors (Disabled by Default)
| Sensor | Unit | Device Class | Description |
|--------|------|--------------|-------------|
| **Energy Total** | kWh | `energy` | Alternative total energy reading |
| **Energy Interval** | kWh | `energy` | Energy consumed in measurement interval |
| **Power** | W | `power` | Instantaneous power reading |
| **Power Average** | W | `power` | Average power over interval |
| **Power Peak** | W | `power` | Peak power demand |
| **Voltage** | V | `voltage` | Line voltage |
| **Current Phase 1/2/3** | A | `current` | Current per phase |
| **Energy Phase 1/2/3** | kWh | `energy` | Energy consumption per phase |
| **Voltage Phase 1/2/3** | V | `voltage` | Voltage per phase |
| **Consumption Interval** | kWh | `energy` | Interval-based consumption |

### Configuration Example
```yaml
# Energy Dashboard Integration
energy:
  sources:
    - type: grid
      flow_from:
        - sensor.loggamera_DEVICE_ID_total_energy_consumption
```

**Update Frequency**: ~30 minutes (API limitation)
**Entity Naming**: `sensor.loggamera_DEVICE_ID_SENSOR_NAME`

## 🌡️ RoomSensor (Temperature and Humidity)

**Primary Use**: Environmental monitoring and climate control
**Home Assistant Integration**: Climate dashboard and automations

### Standard Sensors (Enabled by Default)
| Sensor | Unit | Device Class | Purpose |
|--------|------|--------------|---------|
| **Temperature** | °C | `temperature` | Ambient temperature |
| **Relative Humidity** | % | `humidity` | Air humidity level |

### Detailed RawData Sensors (Disabled by Default)
| Sensor | Unit | Device Class | Description |
|--------|------|--------------|-------------|
| **Battery** | % | `battery` | Sensor battery level |
| **Signal Strength RSSI** | dBm | `signal_strength` | Wireless signal strength |
| **Signal-Noise Ratio** | dB | - | Communication quality metric |
| **Spreading Factor** | - | - | LoRaWAN communication parameter |

### Automation Example
```yaml
automation:
  - alias: "High Temperature Alert"
    trigger:
      platform: numeric_state
      entity_id: sensor.loggamera_DEVICE_ID_temperature
      above: 25
    action:
      service: notify.mobile_app
      data:
        message: "Room temperature is {{ states('sensor.loggamera_DEVICE_ID_temperature') }}°C"
```

**Update Frequency**: Real-time to hourly (device dependent)
**Entity Naming**: `sensor.loggamera_DEVICE_ID_SENSOR_NAME`

## 💧 WaterMeter (Water Consumption)

**Primary Use**: Water usage monitoring and leak detection
**Home Assistant Integration**: Utility monitoring and alerts

### Standard Sensors (Enabled by Default)
| Sensor | Unit | Device Class | Purpose |
|--------|------|--------------|---------|
| **Total Water Consumption** | m³ | `water` | Cumulative water usage |
| **Water Used Since Midnight** | L | `water` | Daily water consumption |

### Detailed RawData Sensors (Disabled by Default)
| Sensor | Unit | Device Class | Description |
|--------|------|--------------|-------------|
| **Meter Value** | m³ | `water` | Raw meter reading |
| **Current Flow** | L/min | `volume_flow_rate` | Real-time water flow rate |
| **Consumption Interval** | L | `water` | Water used in measurement interval |

### Dashboard Example
```yaml
type: entities
title: Water Usage
entities:
  - entity: sensor.loggamera_DEVICE_ID_total_water_consumption
    name: Total Usage
  - entity: sensor.loggamera_DEVICE_ID_water_used_since_midnight
    name: Today's Usage
  - entity: sensor.loggamera_DEVICE_ID_current_flow
    name: Current Flow
```

**Update Frequency**: Varies by device (hourly to daily)
**Entity Naming**: `sensor.loggamera_DEVICE_ID_SENSOR_NAME`

## 🔥 HeatMeter (Heating System Monitoring)

**Primary Use**: Comprehensive heating system monitoring
**Special Note**: No dedicated API endpoint - uses RawData only

### All Sensors via RawData (Disabled by Default)
| Sensor | Unit | Device Class | RawData ID | Description |
|--------|------|--------------|------------|-------------|
| **Total Energy** | kWh | `energy` | 544310 | Cumulative heating energy consumed |
| **Total Volume** | m³ | `water` | 544311 | Total volume of heated medium |
| **Flow Rate** | m³/h | `volume_flow_rate` | 544312 | Current flow rate of heating medium |
| **Flow Temperature** | °C | `temperature` | 544313 | Supply/inlet temperature |
| **Return Temperature** | °C | `temperature` | 544314 | Return/outlet temperature |
| **Temperature Difference** | °C | `temperature` | 544315 | Delta T between flow and return |
| **Error Code** | - | - | 544324 | Device status and error information |

### HeatMeter Monitoring Dashboard
```yaml
type: vertical-stack
title: Heating System
cards:
  - type: entities
    title: Energy & Flow
    entities:
      - sensor.rawdata_DEVICE_ID_heatmeter_total_energy
      - sensor.rawdata_DEVICE_ID_heatmeter_flow_rate
  - type: entities
    title: Temperatures
    entities:
      - sensor.rawdata_DEVICE_ID_heatmeter_flow_temperature
      - sensor.rawdata_DEVICE_ID_heatmeter_return_temperature
      - sensor.rawdata_DEVICE_ID_heatmeter_temperature_difference
```

**API Limitation**: No dedicated `/HeatMeter` endpoint available
**Workaround**: Full support via RawData endpoint with specialized sensor mappings
**Entity Naming**: `sensor.rawdata_DEVICE_ID_heatmeter_SENSOR_NAME`

## 🌡️ HeatPump (Heat Pump Systems)

**Primary Use**: Heat pump monitoring and control
**Home Assistant Integration**: Climate control and efficiency monitoring

### Standard Sensors (Enabled by Default)
| Sensor | Unit | Device Class | Description |
|--------|------|--------------|-------------|
| **Heat Carrier Inlet Temperature** | °C | `temperature` | Heating circuit inlet |
| **Heat Carrier Outlet Temperature** | °C | `temperature` | Heating circuit outlet |
| **Brine Inlet Temperature** | °C | `temperature` | Ground/air circuit inlet |
| **Brine Outlet Temperature** | °C | `temperature` | Ground/air circuit outlet |
| **Reduced Mode** | - | - | Power-saving mode status |
| **Pump Activity** | - | - | Heat pump operational state |
| **Filter Alarm** | - | `problem` | Filter maintenance alert |

### Detailed RawData Sensors (Disabled by Default)
| Sensor | Unit | Device Class | Description |
|--------|------|--------------|-------------|
| **Hot Water Temperature** | °C | `temperature` | Domestic hot water temperature |
| **Set Room Temperature** | °C | `temperature` | Target room temperature |
| **Outdoor Temperature** | °C | `temperature` | External temperature sensor |
| **Hot Gas Temperature** | °C | `temperature` | Refrigerant temperature |
| **Heat Carrier 1** | °C | `temperature` | Primary heating circuit |
| **Brine Incoming/Outgoing** | °C | `temperature` | Geothermal/air temperatures |

**Update Frequency**: Real-time to hourly
**Entity Naming**: `sensor.loggamera_DEVICE_ID_SENSOR_NAME`

## ❄️ CoolingUnit (Cooling Systems)

**Primary Use**: Cooling system monitoring
**Support Level**: Basic (device-specific capabilities)

### Standard Sensors
- Device-specific cooling metrics based on unit capabilities
- Temperature and operational status sensors
- Alarm and status monitoring

**Note**: Sensor availability varies by specific cooling unit model and capabilities.

## 🔌 ChargingStation (EV Charging)

**Primary Use**: Electric vehicle charging monitoring
**Special Note**: No dedicated endpoint - uses RawData only

### Detailed RawData Sensors (Disabled by Default)
| Sensor | Unit | Device Class | Description |
|--------|------|--------------|-------------|
| **Total Consumption** | kWh | `energy` | Lifetime energy delivered |
| **Session Consumption** | kWh | `energy` | Current charging session energy |
| **Consumption Interval** | kWh | `energy` | Energy in measurement period |
| **Voltage Phase 1/2/3** | V | `voltage` | Line voltage per phase |
| **Current Phase 1/2/3** | A | `current` | Charging current per phase |
| **Charging State** | - | - | Current charging status |
| **Load Balanced** | - | - | Load balancing active status |
| **Status Code A/B** | - | - | Device operational status codes |
| **Firmware/Hardware Version** | - | - | Device version information |

### EV Charging Dashboard
```yaml
type: entities
title: EV Charging
entities:
  - sensor.rawdata_DEVICE_ID_chargingstation_total_consumption
  - sensor.rawdata_DEVICE_ID_chargingstation_session_consumption
  - sensor.rawdata_DEVICE_ID_chargingstation_charging_state
  - sensor.rawdata_DEVICE_ID_chargingstation_voltage_phase_1
```

**Entity Naming**: `sensor.rawdata_DEVICE_ID_chargingstation_SENSOR_NAME`

## 🏢 Organization Sensors

**Primary Use**: Multi-organization management and monitoring
**Data Source**: Organizations API endpoint

### Management Sensors (Enabled by Default)
| Sensor | Purpose | Description |
|--------|---------|-------------|
| **Total Device Count** | Infrastructure monitoring | Number of devices in organization |
| **Total Organization Count** | Hierarchy monitoring | Number of accessible organizations |
| **Parent Organization ID** | Hierarchy tracking | Parent organization identifier |
| **Child Organization Count** | Hierarchy monitoring | Number of child organizations |
| **Is Parent Organization** | Context awareness | Boolean: viewing parent organization |
| **User Count** | Access management | Number of users in organization |

### Organization Dashboard
```yaml
type: entities
title: Organization Overview
entities:
  - sensor.loggamera_organization_total_device_count
  - sensor.loggamera_organization_total_organization_count
  - sensor.loggamera_organization_parent_organization_id
  - sensor.loggamera_organization_child_organization_count
  - binary_sensor.loggamera_organization_is_parent_organization
```

**Entity Naming**: `sensor.loggamera_organization_SENSOR_NAME`

## 🔧 Sensor Behavior and Configuration

### Sensor States
- **Standard Sensors**: Enabled by default, provide essential device data
- **RawData Sensors**: Disabled by default to prevent entity spam, manually enable as needed
- **Organization Sensors**: Always enabled for infrastructure monitoring

### Enabling RawData Sensors
1. Go to **Settings** → **Devices & Services** → **Loggamera**
2. Click on the device you want to configure
3. Find the disabled RawData sensors
4. Click **Enable** for sensors you want to use

### Entity Naming Convention
```
Standard sensors:  sensor.loggamera_DEVICE_ID_SENSOR_NAME
RawData sensors:   sensor.rawdata_DEVICE_ID_DEVICE_TYPE_SENSOR_NAME
Organization:      sensor.loggamera_organization_SENSOR_NAME
Binary sensors:    binary_sensor.loggamera_DEVICE_ID_SENSOR_NAME
```

### Device Classes and Units
All sensors include proper Home Assistant device classes for optimal integration:
- **Energy sensors**: Compatible with Energy dashboard
- **Temperature sensors**: Support both Celsius and device-native units
- **Alarm sensors**: Proper binary sensor device classes
- **Flow sensors**: Appropriate volume flow rate device classes

## 📊 Troubleshooting Device Issues

### Missing Devices
1. Run organization mapper: `python tools/organization_mapper.py YOUR_API_KEY --format json`
2. Check organization access permissions
3. Verify devices are visible in Loggamera portal

### Missing Sensors
1. Run sensor mapping validation: `python tools/validate_sensor_mappings.py`
2. Check if RawData sensors need manual enabling
3. Verify device type specific endpoints are working

### "Unknown" Sensors
1. Check API Issues and Workarounds for known mapping issues
2. Use diagnostic tools to identify unmapped sensors
3. Report new sensor types for integration updates

### Data Not Updating
1. Check scan interval settings (default: 20 minutes)
2. Verify device is actively reporting to Loggamera
3. Note PowerMeter limitation (~30 minute update frequency)

For detailed troubleshooting, see the **[Troubleshooting Guide](Troubleshooting-Guide)** and **[Diagnostic Tools Reference](Diagnostic-Tools-Reference)**.