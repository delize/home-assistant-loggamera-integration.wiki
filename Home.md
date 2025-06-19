# Home Assistant Loggamera Integration Wiki

Welcome to the comprehensive documentation wiki for the Home Assistant Loggamera Integration!

## 📚 Documentation Overview

This wiki provides detailed documentation, troubleshooting guides, and technical references for the Loggamera integration. Whether you're a user looking to set up the integration or a developer contributing to the project, you'll find comprehensive resources here.

## 🚀 Quick Navigation

### For Users
- **[Installation and Setup](Installation-and-Setup)** - Installation and basic configuration
- **[Device Support Guide](Device-Support-Guide)** - Supported devices and their sensors
- **[Request Device Support](Request-New-Device-Support)** - Simple guide to get help with new devices
- **[Troubleshooting Guide](Troubleshooting-Guide)** - Common issues and solutions

### For Developers
- **[Development Setup](Development-Setup)** - Pre-commit hooks and development environment
- **[API Reference](API-Issues-and-Workarounds)** - Known API issues and integration workarounds
- **[Diagnostic Tools](Diagnostic-Tools-Reference)** - Comprehensive tooling for testing and debugging
- **[Sensor Mappings](Sensor-Mappings-and-Architecture)** - How sensors are discovered and mapped
- **[New Device Support (Technical)](New-Device-Support-Requests)** - Technical guide for adding device support

### Technical Reference
- **[Integration Architecture](Integration-Architecture)** - How the integration works internally
- **[API Endpoints](API-Endpoints-Reference)** - Loggamera API endpoint documentation
- **[Error Handling](Error-Handling-and-Retry-Logic)** - Retry logic and fault tolerance

## 🔧 Latest Features

### Comprehensive Device Support
- **PowerMeter** - Full energy monitoring with Home Assistant Energy dashboard integration
- **RoomSensor** - Temperature and humidity tracking
- **WaterMeter** - Water consumption monitoring
- **HeatMeter** - Complete heating system monitoring with 7 dedicated sensors
- **HeatPump** - Heat pump system monitoring and control
- **Organization Sensors** - Multi-organization management and tracking

### Advanced Capabilities
- **Retry Logic** - Exponential backoff with circuit breaker pattern
- **Smart Sensor Discovery** - Automatic detection and configuration of unknown sensors
- **Dual Sensor Modes** - Standard sensors (enabled) + detailed RawData sensors (optional)
- **Robust Error Handling** - Graceful fallbacks and comprehensive logging
- **Performance Optimizations** - Reduced API calls and improved caching

## 🛠️ Diagnostic Tools

This integration includes 25+ diagnostic tools for testing, debugging, and configuration:

- **Primary Diagnostics** - Complete API and device testing
- **Sensor Discovery** - Comprehensive endpoint mapping
- **Device Testing** - Per-device type validation
- **Network Diagnostics** - SSL/TLS and connectivity testing
- **Configuration Helpers** - Home Assistant setup generation

## 📖 Documentation Structure

```
├── User Guides
│   ├── Installation and Setup
│   ├── Device Support Guide
│   ├── Configuration Examples
│   └── Troubleshooting Guide
├── Developer Documentation
│   ├── Development Setup
│   ├── API Issues and Workarounds
│   ├── Diagnostic Tools Reference
│   └── Integration Architecture
└── Technical Reference
    ├── Sensor Mappings and Architecture
    ├── API Endpoints Reference
    └── Error Handling and Retry Logic
```

## 🆘 Getting Help

1. **Check the [Troubleshooting Guide](Troubleshooting-Guide)** for common issues
2. **Use the [Diagnostic Tools](Diagnostic-Tools-Reference)** to test your setup
3. **Review [API Issues](API-Issues-and-Workarounds)** for known limitations
4. **Open an issue** on [GitHub](https://github.com/delize/home-assistant-loggamera-integration/issues) if needed

## 🤝 Contributing

Contributions are welcome! See the [Development Setup](Development-Setup) guide to get started with the development environment and code quality tools.

---

**Integration Version**: Latest  
**API Version**: Loggamera Platform API v2  
**Maintained by**: [delize](https://github.com/delize)