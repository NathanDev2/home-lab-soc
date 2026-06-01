# Incident Report 02 — File Integrity Monitoring Test

## Objective

Validate that Wazuh File Integrity Monitoring (FIM) can detect changes made to files within a monitored directory.

## Environment

* Ubuntu Server running Wazuh Manager
* Windows endpoint running Wazuh Agent
* Monitored Directory: `C:\SOC-Test`

## Configuration

The Wazuh agent was configured to monitor the test directory using the Syscheck module.

```xml
<directories realtime="yes">C:\SOC-Test</directories>
```

## Test Activitiesz

The following actions were performed:

1. Created a new file
2. Modified an existing file
3. Renamed a file
4. Deleted a file

## Results

Wazuh successfully detected file integrity changes within the monitored directory.

Alerts were generated for:

* File creation
* File modification
* File deletion

The platform also detected metadata and checksum changes associated with file operations.

## Observations

While Wazuh successfully identified changes to monitored files, the default File Integrity Monitoring configuration did not always clearly indicate high-level actions such as file renames. In some cases, a rename operation appeared as a file deletion followed by a file creation event.

## Security Relevance

File Integrity Monitoring is commonly used to detect:

* Unauthorized file modifications
* Malware deployment
* Configuration tampering
* Persistence mechanisms
* Ransomware activity

## Lessons Learned

Wazuh File Integrity Monitoring provides visibility into file changes but may require additional telemetry sources such as Sysmon for more detailed endpoint activity and context.

## Status

Completed — Successful Detection
