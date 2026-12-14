# Saturno v2.9.8 - EtherNet/IP Smart Browser
**Author:** Ivan Muñoz

## Overview
Saturno is a specialized diagnostic and configuration tool for industrial networks using the **EtherNet/IP** protocol. It allows users to discover devices, inspect their properties, export configurations, and monitor network states. It is particularly useful for Rockwell Automation/Allen-Bradley and Logix-based systems.

---

## Interface Breakdown & Functions

### 1. Devices in Project (Tree View)
Located on the far left, this pane displays the network hierarchy.
- **Root Nodes:** Represent connected controllers, network segments, or IP addresses (e.g., `192.168.132.134 - SoftLogix5800 EtherNet/IP`).
- **Child Nodes:** List the individual devices found on the network (e.g., RSLinx Server, 1789-L60/A, 1789-SIM, CONTROLSMACHINE).
- **Function:** Provides a quick visual overview of the physical and logical layout of the scanned network.

### 2. Network Range & Scanning
Located in the top-left center panel, this section configures how Saturno scans the network.
- **Start / End IP Address:** Defines the IP range to scan (e.g., `192.168.132.134`).
- **Timeout:** Sets the maximum time (in milliseconds) to wait for a device response before moving on.
- **MAC Address/HostName:** Toggles the display of MAC addresses or Hostnames in the tree.
- **MultiThread:** Enables simultaneous scanning of multiple IPs to speed up the discovery process.
- **AutoUpload:** Automatically retrieves device properties upon connection.
- **Details / Slot Details:** Toggles the depth of information retrieved from the devices.
- **Connect:** Initiates the scan and connects to devices in the specified range.
- **Export EDS / Export / Import / Export to DB:** Allows the user to save the discovered network data (including EDS files) locally or to a database, or load previously saved configurations.

### 3. PLC Connection
Located below the Network Range, this manages the active connection to a specific controller.
- **CPU Type:** Toggle between **Logix** and **Micro** architectures.
- **IP Address / MAC Address:** Displays the connection details of the currently targeted PLC.
- **Path / Backplane Slots:** Shows the communication path (useful for routing through different chassis or networks).

### 4. CPU Properties
Located in the top right, this panel displays detailed hardware and firmware information for the selected device.
- **Host Name / Program Name:** Identifies the specific controller.
- **Model:** Shows the exact hardware model (e.g., RSLinx Server).
- **Firmware Version:** Displays the current firmware running on the device (e.g., `1.01`).
- **Product Type / Code:** Standard EtherNet/IP identification codes.
- **Serial #:** The unique hardware serial number of the device.
- **EDS Filename / Icon Name:** Displays the Electronic Data Sheet (EDS) file associated with the device, which defines its parameters and identity.

### 5. CPU State
Located below the CPU Properties, this provides a real-time diagnostic view of the controller's health.
- **OK LED:** Indicates if the device is operating normally.
- **Major/Minor Faults:** Displays any active error codes or faults.
- **Key Position:** Shows the physical key switch position of the controller (e.g., Run, Program, Remote).

### 6. Device List (Data Grid)
Located at the bottom of the screen, this table provides a detailed, sortable list of all devices discovered during the scan.
- **Columns:** Includes ID, IP Address, CPU Type, Slot, Program Name, Model, Firmware Version, Product Type, Serial Number, EDS Filename, LED status, Faults, Key Position, and Timestamps (Created/Updated).
- **Function:** Allows users to quickly audit the entire network's hardware and firmware versions at a glance. (Note: `<no name>` indicates that a device has not been configured with a specific program name).

### 7. Event Log
Located at the very bottom, this text area provides a real-time timestamped log of all actions and errors.
- **Examples:** "IP Address List was generated," "CIP Error 0x0008: Unsupported service."
- **Function:** Crucial for troubleshooting connection issues and tracking the steps taken during a scan.

---

## Common Use Cases
1. **Network Audits:** Scanning a subnet to find all connected EtherNet/IP devices and documenting their firmware versions.
2. **Troubleshooting:** Checking the "CPU State" and "Event Log" to diagnose communication faults or hardware errors.
3. **EDS Management:** Exporting EDS files from live devices to configure them in other PLC programming software (like Studio 5000).
4. **Inventory Management:** Exporting the bottom Data Grid to a database or spreadsheet for asset tracking.