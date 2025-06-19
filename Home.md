# Home Assistant Loggamera Integration Wiki

Welcome to the comprehensive documentation wiki for the Home Assistant Loggamera Integration!

## 📚 Documentation Overview

This wiki provides detailed documentation, troubleshooting guides, and technical references for the Loggamera integration. Whether you're a user looking to set up the integration or a developer contributing to the project, you'll find comprehensive resources here.

## 🚀 Quick Navigation

### For Users
- **[Installation and Setup](Installation-and-Setup)** - Installation and basic configuration
- **[Supported Devices](Supported-Devices)** - Complete device and sensor reference
- **[Screenshots](Screenshots)** - Visual examples of integration functionality
- **[Device Help](Device-Help)** - Get support for device issues
- **[Troubleshooting Guide](Troubleshooting-Guide)** - Common issues and solutions

### For Developers
- **[Development Setup](Development-Setup)** - Pre-commit hooks and development environment
- **[Adding Device Support](Adding-Device-Support)** - Technical guide for implementing new device support
- **[API Reference](API-Issues-and-Workarounds)** - Known API issues and integration workarounds
- **[Diagnostic Tools](Diagnostic-Tools-Reference)** - Comprehensive tooling for testing and debugging
- **[Sensor Mappings](Sensor-Mappings-and-Architecture)** - How sensors are discovered and mapped

### Technical Reference
- **[API Issues and Workarounds](API-Issues-and-Workarounds)** - Known API limitations and integration solutions
- **[Sensor Mappings and Architecture](Sensor-Mappings-and-Architecture)** - Technical implementation details
- **[Diagnostic Tools Reference](Diagnostic-Tools-Reference)** - Comprehensive troubleshooting tools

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
│   ├── Supported Devices (Reference)
│   ├── Device Help (Support Requests)
│   └── Troubleshooting Guide
├── Developer Documentation
│   ├── Development Setup
│   ├── Adding Device Support
│   ├── API Issues and Workarounds
│   └── Diagnostic Tools Reference
└── Technical Reference
    ├── Sensor Mappings and Architecture
    ├── Integration Architecture
    └── API Endpoints Reference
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