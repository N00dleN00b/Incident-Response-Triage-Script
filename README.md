
# Incident Response Automation Lab

## Overview

This lab focuses on developing automated scripts for incident response operations, covering two critical phases: **Preparation** (asset inventory) and **Detection** (suspicious login monitoring). The goal is to understand how automation can enhance security operations through speed, consistency, efficiency, and scalability.

## Lab Objectives

1. Create automated scripts for system asset inventory
2. Develop monitoring scripts to detect unauthorized access attempts
3. Understand the benefits of automation in incident response
4. Document findings and reflect on the automation process

---

## Part 1: Preparation Phase - Asset Inventory Script

### Purpose
Ensure all systems are properly accounted for and up-to-date before an incident occurs.

### Requirements

Create a script (PowerShell, Python, Bash, or Batch) that performs the following tasks:

- **List Active Users**: Identify all enabled user accounts on the system
- **Software Inventory**: Document all installed software and their versions
- **Security Patch Status**: Check for missing security updates
- **Optional Enhancements**:
  - Sysinternals Suite integration (AutoRuns, TCPView, Process Monitor)
  - NirSoft utilities
  - USB device history

### Expected Output

- Complete list of active users with last logon times
- Comprehensive software inventory with version numbers
- Report of missing security patches
- System snapshot for baseline comparison

---

## Part 2: Detection Phase - Suspicious Login Monitoring

### Purpose
Monitor and detect potential brute-force attacks through failed login attempt analysis.

### Requirements

Create a script (Python, PowerShell, Bash, or Batch) that:

- **Parses System Logs**: Extract failed login attempts from system logs
- **IP-Based Analysis**: Identify repeated failures from the same source IP
- **Alert System**: Trigger alerts when thresholds are exceeded (default: 5 failures in 10 minutes)
- **Privileged Account Monitoring**: Track login attempts for administrative accounts

### Testing Procedure

1. Simulate failed login attempts on a test system
2. Verify script detection capabilities
3. Document alert thresholds and response times
4. Record all output for analysis

### Simulation Methods

- Multiple incorrect password attempts
- Using `sudo su` with wrong credentials (Linux)
- Failed RDP connections (Windows)
- SSH brute-force simulation

---

## Bonus Challenge

### Automatic IP Blocking

Enhance the detection script to automatically block source IPs after exceeding the failed login threshold.

**Implementation considerations:**
- Requires elevated privileges (root/administrator)
- Platform-specific implementation (iptables for Linux, Windows Firewall for Windows)
- Must include safeguards against blocking legitimate users
- Should provide unblocking mechanism

---

## Lab Report Structure

Your submission should follow the "Goby" outline format:

### 1. Introduction
- Purpose and scope of the lab
- Importance of automation in IR

### 2. Scripts Used

#### 2.1 Preparation Script
- Script type and language
- Complete source code
- Functionality description

#### 2.2 Detection Script
- Script type and language
- Complete source code
- Detection methodology

### 3. Findings

#### 3.1 System Information Gathering
- Active users list
- Software inventory
- Missing patches report

#### 3.2 Failed Login Detection
- Detection script output
- Simulation methodology
- Pattern analysis

### 4. Reflections on Automation

Discuss the following benefits:

- **Speed**: Time savings in information gathering and threat detection
- **Consistency**: Reliable, repeatable task execution
- **Efficiency**: Reduced manual workload for analysts
- **Scalability**: Easy deployment across multiple systems

Include:
- Challenges encountered
- Potential improvements
- Security insights gained

### 5. Conclusion
- Summary of key findings
- Importance of automation in security operations

### 6. References
- Documentation used
- Tutorials consulted
- Tools referenced

---

## Technical Requirements

### Supported Platforms

- **Windows**: PowerShell, Batch scripts
- **Linux**: Bash, Python scripts
- **Cross-platform**: Python scripts

### Prerequisites

#### Windows
- PowerShell 5.1 or higher
- Administrator privileges for some operations
- Windows Update module (for patch checking)

#### Linux
- Python 3.x
- Root/sudo access for log file reading and IP blocking
- Access to `/var/log/auth.log` or equivalent

### File Paths

Adjust these paths according to your system:

- **Linux logs**: `/var/log/auth.log`, `/var/log/secure`
- **Windows logs**: Event Viewer (Security, System logs)

---

## Sample Code Reference

### Preparation Script (PowerShell Example)

```powershell
# Active users, installed software, missing patches
# See Appendix A in lab document
```

### Detection Script (Python Example)

```python
# Log parsing, IP tracking, threshold alerts
# See Appendix B in lab document
```

### IP Blocking Enhancement (Python)

```python
# iptables integration for automatic blocking
# See Appendix D in lab document
```

---

## Important Notes

### Log File Formats
- Regex patterns must match your specific log format
- Examine logs carefully before running scripts
- Different systems may use different log structures

### Permissions
- IP blocking requires root/administrator access
- Some system queries need elevated privileges
- Test with appropriate permissions first

### Testing
- **Always test on non-production systems first**
- Create controlled test environments
- Document all changes made during testing

### Security Considerations
- Implement safeguards against false positives
- Provide IP unblocking mechanisms
- Consider using professional IPS solutions for production
- Regular review of blocked IPs
- Maintain audit logs of automated actions

---

## Getting Started

1. **Set up test environment**: Use a virtual machine or isolated test system
2. **Choose your scripting language**: Select based on platform and comfort level
3. **Review sample code**: Examine provided examples in appendices
4. **Adapt scripts**: Modify for your specific environment
5. **Test thoroughly**: Verify functionality before deployment
6. **Document everything**: Capture outputs, screenshots, and observations
7. **Complete report**: Follow the Goby outline structure

---

## Resources

### Recommended Tools

- **Sysinternals Suite**: Advanced Windows utilities
- **NirSoft**: System information and monitoring tools
- **Wireshark**: Network traffic analysis
- **Log analysis tools**: grep, awk, sed (Linux)

### Additional Reading

- System log formats and parsing
- Regular expressions for log analysis
- Firewall rule management
- Incident response best practices

---

## Submission Checklist

- [ ] Preparation script (source code)
- [ ] Detection script (source code)
- [ ] Script execution outputs (screenshots/text)
- [ ] Active users list
- [ ] Software inventory
- [ ] Missing patches report
- [ ] Failed login detection results
- [ ] Simulation methodology description
- [ ] Reflections on automation benefits
- [ ] Challenges and lessons learned
- [ ] (Bonus) IP blocking implementation

---

## Support

For questions or issues:
- Review the appendices in the lab document
- Consult system documentation for log formats
- Test scripts incrementally
- Document errors for troubleshooting

---

## License and Usage

This lab is for educational purposes. Ensure you have proper authorization before running security scripts on any system. Always follow your organization's security policies and procedures.

---

**Version**: 1.0  
**Last Updated**: 2025
```
