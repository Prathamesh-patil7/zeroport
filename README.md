# 🛡️ ZeroPort - Advanced Port Scanner

**Offline Powered | Real-Time Scanner | Built by Prathamesh Patil**

ZeroPort is an advanced web-based port scanning and banner fingerprinting tool designed with a dark hacker-style theme. It provides real-time port scanning capabilities with offline vulnerability pattern matching, making it perfect for security professionals and ethical hackers.

## ✨ Features

### 🔍 Core Scanning Capabilities
- **Real-Time Port Scanning**: Multi-threaded TCP port scanning for fast results
- **Banner Grabbing**: Automatic service banner extraction from open ports
- **Domain Resolution**: Support for both IP addresses and domain names
- **Custom Port Ranges**: Flexible port range specification (default: 1-1000)

### 🛡️ Security Analysis
- **Offline Vulnerability Database**: Local pattern matching for known vulnerabilities
- **Risk Assessment**: Automatic risk level classification (LOW/MEDIUM/HIGH)
- **CVE Mapping**: Links detected vulnerabilities to specific CVE identifiers
- **Service Identification**: Automatic service detection based on port numbers

### 🎨 User Interface
- **Dark Hacker Theme**: Kali Linux/Burp Suite inspired dark interface
- **Real-Time Updates**: Live progress tracking with animated status indicators
- **Interactive Results**: Sortable and searchable results table
- **Responsive Design**: Works on desktop and mobile devices

### 📊 Reporting & Export
- **Comprehensive Reports**: Detailed scan reports with timestamps
- **Export Functionality**: Download reports in TXT format
- **Professional Branding**: Includes "Created by Prathamesh Patil" attribution

## 🚀 Quick Start

### Prerequisites
- Python 3.7 or higher
- pip (Python package installer)

### Installation

1. **Clone or Download the Project**
   ```bash
   git clone <repository-url>
   cd ZeroPort
   ```

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Application**
   ```bash
   python app.py
   ```

4. **Access the Web Interface**
   Open your browser and navigate to: `http://localhost:5000`

## 📖 Usage Guide

### Basic Scanning
1. Enter a target IP address or domain name in the "Target" field
2. Optionally specify a port range (default: 1-1000)
3. Click the "Scan" button to start the scan
4. Monitor real-time progress in the progress bar
5. View results in the interactive table

### Understanding Results
- **Port**: The scanned port number
- **Service**: Identified service running on the port
- **Banner**: Service banner information (if available)
- **Risk Level**: Vulnerability risk assessment
- **Vulnerability**: Detailed vulnerability information and CVE references

### Exporting Reports
1. Complete a scan to generate results
2. Click the "Export Report" button
3. Choose your preferred format (TXT)
4. Download the comprehensive scan report

## 🔧 Configuration

### Vulnerability Patterns
The application uses a local `vuln_patterns.json` file for vulnerability detection. This file is automatically created with default patterns on first run.

**Default Patterns Include:**
- vsFTPd 2.3.4 (Backdoor vulnerability)
- OpenSSH 7.2p1 (Outdated version)
- Apache/2.4.18 (Multiple vulnerabilities)
- MySQL 5.5.50 (Critical vulnerabilities)
- And many more...

### Customizing Patterns
You can modify the `vuln_patterns.json` file to add custom vulnerability patterns:

```json
{
  "Service Name Version": {
    "risk": "HIGH|MEDIUM|LOW",
    "description": "Vulnerability description",
    "cve": "CVE-YYYY-XXXX"
  }
}
```

## 🛡️ Security & Ethics

### Important Disclaimers
- **Educational Use Only**: This tool is designed for educational and ethical security testing
- **Authorized Testing**: Only scan systems you own or have explicit permission to test
- **Legal Compliance**: Ensure compliance with local laws and regulations
- **Responsible Disclosure**: Report vulnerabilities through proper channels

### Best Practices
- Always obtain written permission before scanning any system
- Use in controlled environments for learning purposes
- Respect rate limits and network policies
- Follow responsible disclosure practices

## 🏗️ Technical Architecture

### Backend (Python/Flask)
- **Flask Web Framework**: Lightweight and flexible web application
- **Multi-threading**: Concurrent port scanning for improved performance
- **Socket Programming**: Low-level network communication
- **JSON Configuration**: Flexible vulnerability pattern management

### Frontend (HTML/CSS/JavaScript)
- **Bootstrap 5**: Responsive and modern UI components
- **DataTables**: Interactive and sortable results display
- **AJAX**: Asynchronous communication with the backend
- **Custom CSS**: Dark hacker-style theme with animations

### Key Libraries
- `socket`: Network communication and port scanning
- `threading`: Concurrent execution for faster scanning
- `concurrent.futures`: Advanced thread pool management
- `json`: Configuration and data serialization

## 🐛 Troubleshooting

### Common Issues

**Port Scanning Fails**
- Ensure the target is reachable from your network
- Check firewall settings
- Verify target IP/domain is correct

**Slow Scanning**
- Reduce port range for faster results
- Check network connectivity
- Consider scanning during off-peak hours

**Banner Grabbing Issues**
- Some services may not respond to banner requests
- Firewalls may block banner grabbing attempts
- Timeout settings may need adjustment

### Performance Optimization
- Use smaller port ranges for faster results
- Ensure stable network connection
- Close unnecessary applications during scanning

## 📝 License & Attribution

**© 2025 Prathamesh Patil – For Educational & Ethical Use Only**

This project is created for educational purposes and ethical security testing. Please use responsibly and in compliance with applicable laws and regulations.

## 🤝 Contributing

While this is primarily an educational project, suggestions and improvements are welcome:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions, issues, or suggestions:
- Create an issue in the repository
- Ensure you're using the tool ethically and legally
- Provide detailed information about any problems encountered

---

**Remember: With great power comes great responsibility. Use ZeroPort ethically and only on systems you own or have permission to test.**

*Built with ❤️ by Prathamesh Patil* "# zeroport" 
# zeroport
# zeroport
