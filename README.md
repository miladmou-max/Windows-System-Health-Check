# Windows System Health Check

**A PowerShell-based Windows system diagnostic and monitoring tool for IT Support and System Administration.**

Windows System Health Check collects Windows system and hardware health information, performs diagnostic checks, and generates structured CSV reports and an HTML health dashboard. It also supports controlled test modes for validating warning and critical health-state handling.

This project demonstrates practical skills in Windows administration, PowerShell scripting, troubleshooting, system monitoring, reporting, logging, and IT automation.

## Features

### System Monitoring
- **System Information:** Collects computer and Windows operating system details.
- **CPU Monitoring:** Collects processor usage information and evaluates CPU status.
- **RAM Monitoring:** Measures memory usage and available physical memory.
- **Disk Space Monitoring:** Reports drive usage and checks free-space thresholds.
- **Physical Disk Health:** Retrieves available physical disk health information.
- **NVMe / SMART Monitoring:** Collects available NVMe health attributes and temperature information.
- **Battery Monitoring:** Reports available battery capacity, health, and status information.

### Diagnostics
- **Network Connectivity:** Tests TCP connectivity to `www.microsoft.com` on port `443`.
- **Windows Services:** Summarizes running and stopped Windows services.
- **Overall Health Assessment:** Combines component results into an overall health status.
- **Test Modes:** Simulates `WARNING` and `CRITICAL` conditions to validate status detection and reporting.
- **Battery Failure Simulation/Override:** The `-BatteryFailed` switch manually sets battery status to `FAILED` for testing/reporting purposes. Use it only when appropriate; it does not physically test the battery.

### Reporting and Logging
- **CSV Reports:** Exports component and summary data to structured CSV files.
- **HTML Dashboard:** Generates an HTML health report with diagnostic results and status indicators.
- **Health History:** Records historical health results.
- **History Comparison:** Compares selected values from the previous run with the current run.
- **Event Logging:** Records relevant execution events and errors.
- **Transcript Logging:** Captures PowerShell session output when transcript logging is available.

## Requirements

- Windows 10 or Windows 11
- Windows PowerShell 5.1 or later
- Permissions sufficient to collect the requested system information
- No additional PowerShell modules required for standard functionality

*Note: Hardware information availability varies by device. Battery, physical disk, and NVMe/SMART data may be unavailable or incomplete on some systems.*

## Usage

Open PowerShell and navigate to the project directory.

### Standard Health Check

```powershell
.\HealthCheck.ps1
```

### Simulate a Warning Condition

```powershell
.\HealthCheck.ps1 -TestMode Warning
```

### Simulate a Critical Condition

```powershell
.\HealthCheck.ps1 -TestMode Critical
```

### Manually Set Battery Status to FAILED

```powershell
.\HealthCheck.ps1 -BatteryFailed
```

`-BatteryFailed` is a manual status override/simulation. It does not independently confirm physical battery failure.

### Execution Policy Note

If PowerShell blocks the script because it is not digitally signed, review your organization's execution-policy requirements. For a temporary, current-session-only setting, you can use:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

This setting applies only to the current PowerShell process/session. Use it only if permitted in your environment.

## Health Status Levels

| Status | Description |
|---|---|
| `OK` | The component is operating within expected conditions. |
| `WARNING` | A potential issue or threshold condition has been detected. |
| `CRITICAL` | A serious issue or critical test condition has been detected. |
| `UNKNOWN` | Health could not be determined from the available information. |
| `FAILED` | Battery status has been manually set to failed using the battery override. |

## Generated Reports

Reports are generated in the project directory.

| File | Description |
|---|---|
| `CPUReport.csv` | CPU usage and status information |
| `RAMReport.csv` | Memory usage and status information |
| `DiskReport.csv` | Drive usage and disk status information |
| `SystemHealthReport.csv` | Detailed system health data |
| `NVMeReport.csv` | Available NVMe health and temperature data |
| `NetworkReport.csv` | TCP connectivity test results |
| `ServiceReport.csv` | Windows service statistics |
| `BatteryReport.csv` | Available battery information and status |
| `HealthSummary.csv` | Overall health summary |
| `HealthHistory.csv` | Historical health records and comparisons |
| `HealthReport.html` | HTML health dashboard |

Log and transcript files may also be created, depending on runtime conditions.

## Technologies

- Windows PowerShell 5.1
- Windows Administration
- WMI / CIM
- TCP/IP Networking
- Windows Services
- CSV Data Export
- HTML Reporting
- Logging and Error Handling
- Git & GitHub

## Project Information

- **Version:** 1.4
- **Platform:** Windows 10 / Windows 11
- **Category:** IT Support & System Administration
- **Project Type:** Personal IT Automation Portfolio Project

## Author

**Milad**

---

*Developed as a practical portfolio project demonstrating Windows administration, system diagnostics, reporting, and IT automation skills.*

## Report Preview

![Health Report](HealthReport-Screenshot.png)

