# Diagnostic Tools Reference

The Loggamera integration includes **25+ comprehensive diagnostic tools** for testing, debugging, and configuration. These tools help identify issues, validate setups, and provide detailed information for troubleshooting.

## 🚀 Quick Start Commands

**Run these first for any issue:**

```bash
# 1. Primary diagnostic (always run first)
python tools/loggamera_diagnostic.py YOUR_API_KEY --verbose

# 2. Complete infrastructure mapping
python tools/organization_mapper.py YOUR_API_KEY --format json --verbose

# 3. Basic connectivity test
python tools/test_connection.py YOUR_API_KEY
```

## 📋 Tool Categories

| Category | Tools | Purpose |
|----------|-------|---------|
| **[Core Diagnostics](#-core-diagnostic-tools)** | 3 tools | Primary testing and infrastructure mapping |
| **[API Testing](#-api-testing-and-exploration-tools)** | 3 tools | Endpoint testing and exploration |
| **[Sensor Mapping](#-sensor-mapping-and-coverage-tools)** | 4 tools | Sensor coverage and mapping validation |
| **[Device-Specific](#-device-specific-testing-tools)** | 6 tools | PowerMeter, HeatMeter, and device analysis |
| **[Integration](#-integration-specific-testing-tools)** | 4 tools | Home Assistant integration testing |
| **[Configuration](#-home-assistant-configuration-tools)** | 1 tool | HA dashboard and config generation |
| **[Network/SSL](#-network-and-ssl-tools)** | 2 tools | Connectivity and certificate diagnostics |
| **[Development](#️-development-and-maintenance-tools)** | 2 tools | Version management and maintenance |

## 🔧 Core Diagnostic Tools

### 1. Primary Diagnostic Tool ⭐

**File**: `tools/loggamera_diagnostic.py`
**Priority**: **Always run this first**

```bash
python tools/loggamera_diagnostic.py YOUR_API_KEY --verbose
python tools/loggamera_diagnostic.py YOUR_API_KEY --org-id ORG_ID
```

**What it does**:
- Tests API connectivity and SSL/TLS certificates
- Validates API key and organization access
- Discovers all devices and capabilities across all endpoints
- Tests all available API endpoints systematically
- Provides detailed error analysis and recommendations
- Generates comprehensive diagnostic summary

**Output includes**:
- SSL/TLS certificate validation
- API key authentication status
- Organization and device discovery results
- Endpoint availability matrix
- Error analysis and troubleshooting steps
- System information (Python, OpenSSL, certificates)

**Use for**: Any connectivity, device discovery, or general issues

### 2. Organization Infrastructure Mapper ⭐

**File**: `tools/organization_mapper.py`
**Priority**: **Essential for device/sensor issues**

```bash
# JSON format (detailed analysis)
python tools/organization_mapper.py YOUR_API_KEY --format json --verbose

# Markdown format (readable report)
python tools/organization_mapper.py YOUR_API_KEY --format markdown --output mapping.md

# CSV format (spreadsheet analysis)
python tools/organization_mapper.py YOUR_API_KEY --format csv --output devices.csv
```

**What it does**:
- Maps ALL devices across ALL accessible organizations
- Discovers ALL sensors for each device type
- Tests endpoint coverage for each device
- Generates detailed reports in JSON, CSV, or Markdown format
- Provides comprehensive sensor statistics and mapping coverage
- Shows organization hierarchy and device relationships

**Output includes**:
- Complete device inventory across all organizations
- Sensor discovery results for each device
- Endpoint availability matrix by device type
- Sensor mapping coverage statistics
- Organization hierarchy structure
- Missing sensor identification

**Use for**: Missing devices/sensors, sensor mapping validation, infrastructure overview

### 3. Basic Connectivity Test

**File**: `tools/test_connection.py`

```bash
python tools/test_connection.py YOUR_API_KEY
python tools/test_connection.py YOUR_API_KEY ORGANIZATION_ID
```

**What it does**:
- Tests basic API connectivity with detailed SSL/TLS diagnostics
- Validates API key authentication
- Checks organization and device access permissions
- Provides system information for debugging
- Tests DNS resolution and network connectivity

**Use for**: Basic connectivity troubleshooting, SSL certificate issues, authentication problems

## 🌐 API Testing and Exploration Tools

### 4. API Explorer

**File**: `tools/loggamera_api_explorer.py`

```bash
# Test Organizations endpoint
python tools/loggamera_api_explorer.py YOUR_API_KEY Organizations

# Test device-specific endpoints
python tools/loggamera_api_explorer.py YOUR_API_KEY PowerMeter --device-id 12345
python tools/loggamera_api_explorer.py YOUR_API_KEY RawData --device-id 67890 --verbose
python tools/loggamera_api_explorer.py YOUR_API_KEY Capabilities --device-id 12345
```

**Available endpoints**: Organizations, Devices, PowerMeter, RoomSensor, WaterMeter, RawData, GenericDevice, Capabilities, Scenarios

**What it does**:
- Tests specific API endpoints with detailed response analysis
- Validates endpoint responses and error handling
- Provides raw API response data for debugging
- Tests endpoint availability for specific devices

**Use for**: Endpoint-specific testing, API response debugging, exploring API behavior

### 5. Basic API Test

**File**: `tools/api_test.py`

```bash
python tools/api_test.py YOUR_API_KEY
```

**What it does**:
- Performs basic API functionality tests
- Validates core endpoint responses
- Quick API health check

**Use for**: Quick API validation, basic functionality testing

### 6. Comprehensive Sensor Discovery

**File**: `tools/comprehensive_sensor_discovery.py`

```bash
python tools/comprehensive_sensor_discovery.py
```

**What it does**:
- Tests ALL 30+ possible API endpoints against ALL devices
- Discovers every available sensor across all endpoints
- Creates comprehensive sensor mapping database
- Generates detailed coverage reports

**Use for**: Complete sensor discovery, endpoint coverage analysis, integration development

## 🎯 Sensor Mapping and Coverage Tools

### 7. Sensor Mapping Validation ⭐

**File**: `tools/validate_sensor_mappings.py`

```bash
python tools/validate_sensor_mappings.py
```

**What it does**:
- Tests ALL sensor mappings across ALL organizations and devices
- Identifies unmapped sensors with detailed analysis
- Suggests mappings for new/unknown sensors with device class recommendations
- Validates endpoint coverage by device type
- Provides mapping coverage statistics and recommendations

**Output includes**:
- Complete sensor mapping validation results
- Unmapped sensor identification and analysis
- Device class recommendations for new sensors
- Mapping coverage statistics by device type
- Integration improvement suggestions

**Use for**: Missing sensors, "Unknown" sensors, sensor coverage validation

### 8. Coverage Testing Tools

**Files**: `tools/check_actual_coverage.py`, `tools/test_coverage_improvement.py`, `tools/final_coverage_test.py`

```bash
python tools/check_actual_coverage.py          # Real coverage using integration mappings
python tools/test_coverage_improvement.py      # Coverage improvement analysis
python tools/final_coverage_test.py           # Final coverage validation
```

**What they do**:
- Test actual sensor mapping coverage using real integration data
- Analyze coverage improvements and missing mappings
- Validate final sensor coverage completeness

**Use for**: Validating sensor mapping completeness, testing integration coverage

## 🔌 Device-Specific Testing Tools

### 9. PowerMeter Analysis Tools

**Files**: `tools/analyze_power_meter.py`, `tools/basic_powermeter_output.py`, `tools/test_powermeter.py`

```bash
python tools/analyze_power_meter.py YOUR_API_KEY DEVICE_ID
python tools/basic_powermeter_output.py YOUR_API_KEY DEVICE_ID
python tools/test_powermeter.py YOUR_API_KEY --verbose
```

**What they do**:
- Analyze PowerMeter devices in comprehensive detail
- Extract all available PowerMeter data points and sensors
- Test PowerMeter-specific functionality and endpoints
- Validate energy consumption data accuracy

**Use for**: PowerMeter-specific issues, energy monitoring problems, detailed power analysis

### 10. PowerMeter Update Monitoring

**Files**: `tools/monitor_powermeter_updates.py`, `tools/analyze_update_frequency.py`

```bash
# Monitor updates over time (hours/days)
python tools/monitor_powermeter_updates.py --api-key YOUR_API_KEY --device-id DEVICE_ID --interval 60 --duration 24

# Analyze logged update patterns
python tools/analyze_update_frequency.py powermeter_logs/logfile.log
```

**What they do**:
- Monitor PowerMeter data updates over extended periods
- Analyze update patterns and frequencies
- Generate update frequency statistics and recommendations
- Help determine optimal polling intervals

**Use for**: Data update issues, optimizing polling intervals, analyzing PowerMeter update patterns

### 11. HeatMeter Testing Tools

**Files**: `tools/test_heatmeter_api.py`, `tools/test_heatmeter_support.py`

```bash
python tools/test_heatmeter_api.py
python tools/test_heatmeter_support.py
```

**What they do**:
- Test HeatMeter API functionality without Home Assistant
- Validate HeatMeter support and organization hierarchy
- Test HeatMeter sensor detection and mapping via RawData endpoint

**Use for**: HeatMeter-specific issues, heating system monitoring problems, RawData endpoint testing

## 🏠 Integration-Specific Testing Tools

### 12. Organization Sensor Testing ⭐

**Files**: `tools/test_device_counter.py`, `tools/test_device_counter_simple.py`, `tools/test_user_count.py`

```bash
python tools/test_device_counter.py            # Comprehensive organization sensor testing
python tools/test_device_counter_simple.py     # Simple device counter test
python tools/test_user_count.py                # User count and organization testing
```

**What they do**:
- Test device counter sensor functionality comprehensively
- Validate organization sensor availability and values
- Test edge cases and error handling for organization sensors
- Simulate Home Assistant integration scenarios

**Use for**: Organization sensors showing as "Unavailable", incorrect values, or display issues

### 13. Integration Validation Tools

**Files**: `tools/test_integration_logs.py`, `tools/validate_fix.py`

```bash
python tools/test_integration_logs.py
python tools/validate_fix.py
```

**What they do**:
- Simulate Home Assistant integration scenarios
- Validate fixes for specific integration issues
- Test sensor availability and value correctness

**Use for**: Home Assistant integration issues, validating bug fixes

## 🏡 Home Assistant Configuration Tools

### 14. Configuration Helper

**File**: `tools/ha_sensor_config_helper.py`

```bash
python tools/ha_sensor_config_helper.py YOUR_API_KEY DEVICE_ID
```

**What it does**:
- Generates YAML configuration snippets for Home Assistant dashboards
- Creates energy dashboard configuration
- Provides sensor entity configuration examples
- Helps with manual Home Assistant sensor setup

**Output includes**:
- Dashboard card configurations
- Energy dashboard setup YAML
- Sensor entity configurations
- Automation examples

**Use for**: Setting up custom dashboards, energy monitoring, Home Assistant configuration examples

## 🔒 Network and SSL Tools

### 15. TLS/SSL Diagnostic Script ⭐

**File**: `tools/diagnose_tls.sh`

```bash
bash tools/diagnose_tls.sh
```

**What it does**:
- Comprehensive SSL/TLS certificate diagnostics
- Tests certificate chains and validation
- Provides certificate fix recommendations
- Downloads and installs missing certificates
- Tests connectivity to Loggamera API with SSL verification

**Output includes**:
- Certificate chain analysis
- SSL/TLS configuration validation
- Automatic certificate fixes
- Connectivity test results

**Use for**: SSL certificate issues, `CERTIFICATE_VERIFY_FAILED` errors, Docker certificate problems

### 16. Insecure API Client (Debug Only)

**File**: `tools/api_client_insecure.py`

```bash
python tools/api_client_insecure.py YOUR_API_KEY
```

**⚠️ Warning**: This tool disables SSL verification and should only be used for debugging SSL-related issues.

**What it does**:
- Tests API connectivity without SSL verification
- Helps isolate SSL-related issues from API problems
- Validates API functionality when SSL is the problem

**Use for**: **Only when SSL issues prevent normal API testing** and you need to isolate the problem

## 🛠️ Development and Maintenance Tools

### 17. Version Manager

**File**: `tools/version_manager.py`

```bash
python tools/version_manager.py
```

**What it does**:
- Manages integration version information
- Validates version consistency across files
- Updates version numbers across the integration

**Use for**: Development version management, release preparation

## 📊 Tool Usage Workflows

### For Connection Issues
```bash
# 1. Basic connectivity
python tools/test_connection.py YOUR_API_KEY

# 2. Comprehensive diagnostics
python tools/loggamera_diagnostic.py YOUR_API_KEY --verbose

# 3. SSL certificate issues
bash tools/diagnose_tls.sh
```

### For Missing Devices/Sensors
```bash
# 1. Complete infrastructure mapping
python tools/organization_mapper.py YOUR_API_KEY --format json

# 2. Sensor mapping validation
python tools/validate_sensor_mappings.py

# 3. Comprehensive diagnostics
python tools/loggamera_diagnostic.py YOUR_API_KEY --verbose
```

### For Data Update Issues
```bash
# 1. Monitor updates over time
python tools/monitor_powermeter_updates.py --api-key YOUR_API_KEY --device-id DEVICE_ID --duration 2

# 2. Device-specific analysis
python tools/analyze_power_meter.py YOUR_API_KEY DEVICE_ID

# 3. Comprehensive diagnostics
python tools/loggamera_diagnostic.py YOUR_API_KEY --verbose
```

### For "Unavailable" Sensors
```bash
# 1. Organization sensor testing
python tools/test_device_counter.py

# 2. Integration validation
python tools/test_integration_logs.py

# 3. Fix validation
python tools/validate_fix.py
```

### For Sensor Mapping Issues
```bash
# 1. Sensor mapping validation
python tools/validate_sensor_mappings.py

# 2. Coverage analysis
python tools/check_actual_coverage.py

# 3. Infrastructure mapping
python tools/organization_mapper.py YOUR_API_KEY --format markdown
```

## 🔧 Tool Installation and Setup

### Prerequisites
```bash
# Navigate to tools directory
cd /config/custom_components/loggamera/tools

# Install dependencies (if needed)
pip install requests certifi

# Make tools executable
chmod +x *.py *.sh
```

### Running Tools
```bash
# From Home Assistant container
docker exec -it homeassistant python /config/custom_components/loggamera/tools/TOOL_NAME.py

# From shell (if in tools directory)
python TOOL_NAME.py YOUR_API_KEY

# For shell scripts
bash diagnose_tls.sh
```

## 📝 Output and Analysis

### Saving Diagnostic Output
```bash
# Save primary diagnostic output
python tools/loggamera_diagnostic.py YOUR_API_KEY --verbose > diagnostic_output.txt 2>&1

# Save organization mapping
python tools/organization_mapper.py YOUR_API_KEY --format json > organization_mapping.json 2>&1

# Save markdown report
python tools/organization_mapper.py YOUR_API_KEY --format markdown --output infrastructure_report.md
```

### Analyzing Results

**Primary Diagnostic Output Sections**:
1. **System Information**: Python version, SSL, certificates
2. **API Connectivity**: Authentication, SSL/TLS validation
3. **Organization Discovery**: Available organizations and access
4. **Device Discovery**: All devices across all organizations
5. **Endpoint Testing**: Availability matrix by device type
6. **Error Analysis**: Detailed error information and recommendations

**Organization Mapper Output**:
- Complete device inventory with sensor counts
- Endpoint availability matrix
- Sensor mapping coverage statistics
- Organization hierarchy information

## 🔒 Security Best Practices

### API Key Protection
When sharing diagnostic output:
- Replace API keys with `YOUR_API_KEY_HERE`
- Replace organization IDs with `YOUR_ORG_ID_HERE`
- Replace device IDs with generic numbers
- Remove specific device names or locations

### Sanitizing Output
```bash
# Example sanitization command
python tools/loggamera_diagnostic.py YOUR_API_KEY --verbose | \
  sed 's/YOUR_ACTUAL_API_KEY/YOUR_API_KEY_HERE/g' | \
  sed 's/12345678/DEVICE_ID_HERE/g' > sanitized_output.txt
```

## 🆘 Support Integration

When opening GitHub issues, include:

1. **Integration version** (from HACS or manifest.json)
2. **Home Assistant version**
3. **Output from primary diagnostic tool**
4. **Organization mapping** (for device/sensor issues)
5. **Relevant tool output** for specific issues

**Required diagnostic commands**:
```bash
python tools/loggamera_diagnostic.py YOUR_API_KEY --verbose > diagnostic.txt 2>&1
python tools/organization_mapper.py YOUR_API_KEY --format json > mapping.json 2>&1
```

These diagnostic tools provide comprehensive insight into the integration's operation and help developers quickly identify and resolve issues. Always run the appropriate tools before requesting support!