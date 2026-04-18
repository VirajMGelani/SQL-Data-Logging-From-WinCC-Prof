# SQL Data Logging from WinCC Professional (TIA Portal v19)

## Overview

This repository demonstrates a complete implementation of SQL-based data logging and reporting using **WinCC Professional V19 (TIA Portal)** integrated with **Microsoft SQL Server** via **ODBC connectivity**.

The project focuses on two primary functionalities:

1. **Cyclic data logging from WinCC to SQL database (1-second interval)**
2. **Automated data extraction from SQL to Excel with a predefined reporting template**

This setup is suitable for SCADA-driven industrial environments where structured data storage and professional reporting are required.

---

## System Architecture

**WinCC Runtime (TIA Portal V19)**
⬇ (VBScript / ODBC)
**Microsoft SQL Server (Database Engine)**
⬇
**Excel Report Generation (Preformatted Template)**

---

## Technologies Used

* WinCC Professional V19 (TIA Portal)
* VBScript (for scripting inside WinCC)
* Microsoft SQL Server
* ODBC Data Source (DSN-based connection)
* Excel Automation / Structured Export

---

## Features

### 1. Cyclic Data Logging (1-Second Interval)

* Continuous logging of process data from WinCC runtime
* Uses VBScript with **ADODB.Connection**
* Executes SQL `INSERT` queries every 1 second
* Designed for:

  * Real-time monitoring
  * Historical data storage
  * Traceability

#### Key Characteristics:

* Configurable logging interval (currently set to 1s)
* Supports multiple tags (pressure, flow, RPM, etc.)
* Reliable ODBC-based communication
* Structured database schema

---

### 2. SQL to Excel Report Generation

* Fetches selected data from SQL database
* Generates a **new Excel file** based on a predefined layout
* Maintains:

  * Custom logos
  * Header formatting
  * Structured tables
  * Report styling (similar to industrial test reports)

#### Key Capabilities:

* User-defined data filtering (date/time range)
* Template-based report generation
* Clean and formatted output (ready for submission or audit)
* No manual editing required

---

## Use Cases

* Production line monitoring
* Batch reporting systems
* Industrial audit documentation
* Performance analysis reports

---

## Advantages

* Lightweight and flexible (VBScript-based)
* No additional middleware required
* Fully customizable reporting format
* Scalable for large datasets
* Compatible with standard industrial SCADA workflows

---

## License

This project is open-source and can be modified as per project requirements.
