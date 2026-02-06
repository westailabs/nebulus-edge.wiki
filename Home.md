# Nebulus Edge Wiki

Welcome to the **Nebulus Edge** documentation! This wiki provides comprehensive guides for deploying, configuring, and maintaining your privacy-first AI appliance.

## 🎯 What is Nebulus Edge?

Nebulus Edge is a production-grade, edge-deployed AI system designed for small businesses handling sensitive data. It runs powerful local LLMs on Apple Silicon with a turnkey, on-premise solution.

**Target Users:**
- Medical practices (HIPAA-compliant)
- Law firms (attorney-client privilege)
- Accountants (client confidentiality)
- Car dealerships (customer privacy)

**Key Value Proposition:** Customer owns the hardware. Data never leaves the box.

## 📚 Documentation

### Getting Started
- **[Installation Guide](Installation-Guide)** - Step-by-step setup for Mac mini M4 Pro
- **[Quick Start](Quick-Start)** - Get up and running in 15 minutes
- **[Architecture Overview](Architecture-Overview)** - System design and components

### Configuration
- **[Configuration Guide](Configuration-Guide)** - Environment variables and settings
- **[Audit Logging](Audit-Logging)** - HIPAA-compliant audit system setup
- **[Model Configuration](Model-Configuration)** - LLM model selection and tuning

### API Documentation
- **[Brain API Reference](Brain-API-Reference)** - LLM inference endpoints
- **[Intelligence API Reference](Intelligence-API-Reference)** - Data analytics endpoints

### Operations
- **[Deployment Guide](Deployment-Guide)** - PM2 and Docker deployment
- **[Monitoring](Monitoring)** - Health checks and performance monitoring
- **[Backup & Recovery](Backup-Recovery)** - Data protection strategies
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

### Development
- **[Development Setup](Development-Setup)** - Setting up a dev environment
- **[Testing Guide](Testing-Guide)** - Running and writing tests
- **[Contributing](Contributing)** - How to contribute to the project

### Compliance
- **[HIPAA Compliance](HIPAA-Compliance)** - Meeting healthcare regulations
- **[Security Best Practices](Security-Best-Practices)** - Hardening your deployment
- **[Audit Export Guide](Audit-Export-Guide)** - Generating compliance reports

## 🚀 Quick Links

- [GitHub Repository](https://github.com/jlwestsr/nebulus-edge)
- [Release Notes](https://github.com/jlwestsr/nebulus-edge/releases)
- [Issue Tracker](https://github.com/jlwestsr/nebulus-edge/issues)

## 📊 System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **Chip** | Apple M1 | Apple M4 Pro |
| **Memory** | 24GB | 48GB+ |
| **Storage** | 50GB free | 100GB+ SSD |
| **OS** | macOS 14+ | macOS 15+ |

## 🔒 Security & Privacy

Nebulus Edge is designed with privacy as a core principle:

- ✅ **Local Processing**: All data stays on-device
- ✅ **Audit Logging**: 7-year retention for compliance
- ✅ **PII Detection**: Automatic sensitive data tracking
- ✅ **Tamper Detection**: Signed audit exports

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/jlwestsr/nebulus-edge/issues)
- **Discussions**: [GitHub Discussions](https://github.com/jlwestsr/nebulus-edge/discussions)
- **Documentation**: This wiki

## 🎓 Learning Path

1. Start with [Installation Guide](Installation-Guide)
2. Follow the [Quick Start](Quick-Start)
3. Configure [Audit Logging](Audit-Logging) for compliance
4. Explore the [Intelligence API](Intelligence-API-Reference)
5. Set up [Monitoring](Monitoring) for production
6. Review [HIPAA Compliance](HIPAA-Compliance) requirements

---

**Version**: 0.1.0 (Phase 1 Complete)
**Last Updated**: February 6, 2026
**License**: MIT
