# 📡 Telecom ETL Project

> **ETL Pipeline using SQL Server Integration Services (SSIS)**

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Project Objectives](#-project-objectives)
- [Business Scenario](#-business-scenario)
- [ETL Architecture](#-etl-architecture)
- [Data Sources](#-data-sources)
- [ETL Workflow](#-etl-workflow)
- [Control Flow](#-control-flow)
- [Data Flow](#-data-flow)
- [Data Cleaning](#-data-cleaning)
- [Lookup Transformation](#-lookup-transformation)
- [Derived Column Transformations](#-derived-column-transformations)
- [SNR and TAC Calculation](#-snr-and-tac-calculation)
- [Data Loading](#-data-loading)
- [Error Handling](#-error-handling)
- [SSIS Components](#-ssis-components)
- [Technologies](#-technologies)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)
- [Data Quality](#-data-quality)
- [ETL Pipeline Summary](#-etl-pipeline-summary)
- [Skills Demonstrated](#-skills-demonstrated)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

# 📌 Project Overview

This project is a complete **ETL (Extract, Transform, Load) pipeline** developed using **SQL Server Integration Services (SSIS)**.

The project processes raw **telecom transaction data** stored in **TXT/CSV files**, performs several data cleaning and transformation operations, enriches the data using subscriber information, calculates additional telecom metrics, and finally loads the processed data into **SQL Server**.

The project demonstrates practical experience in:

- Data Extraction
- Data Cleaning
- Data Transformation
- Data Enrichment
- Data Validation
- Data Loading
- Error Handling
- SQL Server Integration Services

---

# 🎯 Project Objectives

The main objectives of this project are:

- Extract telecom transaction data from flat files.
- Process raw telecom data using SSIS.
- Clean missing and invalid values.
- Replace blank values with `NULL`.
- Retrieve Subscriber IDs using a Lookup transformation.
- Enrich transaction data with subscriber information.
- Calculate **SNR** and **TAC**.
- Load the transformed data into SQL Server.
- Handle rejected records using SSIS Error Output.
- Build a complete and reliable ETL pipeline.

---

# 💼 Business Scenario

Telecom companies generate large amounts of transaction data from different sources.

The raw data may contain:

- Missing values
- Blank fields
- Inconsistent data
- Subscriber-related information
- Telecom metrics
- Transaction information

The purpose of this ETL process is to transform the raw data into a cleaner and more structured format that can be stored in SQL Server and used for further analysis and reporting.

---

# 🏗️ ETL Architecture

The project follows the standard ETL architecture:

```text
                 SOURCE
                   │
                   ▼
          ┌─────────────────┐
          │    TXT / CSV    │
          │   Telecom Data  │
          └────────┬────────┘
                   │
                   ▼
                EXTRACT
                   │
                   ▼
          ┌─────────────────┐
          │  Flat File      │
          │     Source      │
          └────────┬────────┘
                   │
                   ▼
               TRANSFORM
                   │
       ┌───────────┼────────────┐
       │           │            │
       ▼           ▼            ▼
    Cleaning    Lookup      Calculations
       │           │            │
       └───────────┼────────────┘
                   │
                   ▼
                  LOAD
                   │
                   ▼
          ┌─────────────────┐
          │   SQL Server    │
          │   Destination   │
          └────────┬────────┘
                   │
             ┌─────┴─────┐
             ▼           ▼
        Successful      Errors
         Records        Records
```

---

# 📂 Data Sources

The source data is stored in **TXT/CSV flat files**.

The files are connected to SSIS using a:

### Flat File Connection Manager

```text
TXT / CSV File
      │
      ▼
Flat File Connection Manager
      │
      ▼
Flat File Source
```

The Flat File Source reads the raw telecom transaction records and sends them to the SSIS Data Flow.

---

# 🔄 ETL Workflow

The main ETL workflow is:

```text
TXT / CSV Files
       │
       ▼
FF SRC Read Transaction
       │
       ▼
Replace Blank with NULL
       │
       ▼
Lookup Subscriber ID
       │
       ▼
Get Subscriber ID
       │
       ▼
Calculate SNR and TAC
       │
       ▼
Load Transaction
       │
       ├──────────────► SQL Server
       │
       └──────────────► Error Destination
```

---

# 🎛️ Control Flow

The **Control Flow** is responsible for controlling the execution of the SSIS package.

It defines the order in which tasks are executed and manages the overall ETL workflow.

The Control Flow can be used to:

- Execute Data Flow Tasks.
- Define task dependencies.
- Control package execution.
- Manage ETL workflow.
- Handle success and failure paths.

### Control Flow Concept

```text
Start
  │
  ▼
ETL Task
  │
  ▼
Data Flow Task
  │
  ▼
Load Data
  │
  ▼
End
```

---

# 🔄 Data Flow

The main Data Flow contains the extraction, transformation, lookup, calculation, and loading operations.

The actual SSIS components used in the project are:

```text
FF SRC Read Transaction
          │
          ▼
DER - Replace Blank with Null
          │
          ▼
LKP Subscriber ID
          │
          ▼
DER Get Subscriber ID
          │
          ▼
DER Calculate SNR and TAC
          │
          ▼
OLEDB DEST Load Transaction
          │
          ▼
SQL Server
```

Error records are redirected to:

```text
OLEDB DEST ERROR Destination Outputs
```

---

# 1️⃣ Flat File Source

## Component

```text
FF SRC Read Transaction
```

The **Flat File Source** is responsible for extracting telecom transaction data from TXT/CSV files.

### Responsibilities

- Read source files.
- Parse columns.
- Read transaction records.
- Pass raw data into the Data Flow.

```text
TXT / CSV
   │
   ▼
Flat File Source
   │
   ▼
Raw Transaction Data
```

---

# 2️⃣ Replace Blank with NULL

## Component

```text
DER - Replace Blank with Null
```

A **Derived Column Transformation** is used to identify blank values and replace them with SQL `NULL`.

### Transformation

```text
Blank Value
     │
     ▼
    NULL
```

### Purpose

This transformation helps to:

- Handle missing values.
- Improve data quality.
- Standardize missing data.
- Prepare records for SQL Server.

---

# 3️⃣ Lookup Subscriber ID

## Component

```text
LKP Subscriber ID
```

A **Lookup Transformation** is used to retrieve the appropriate Subscriber ID from a reference dataset.

### Process

```text
Transaction Data
       │
       ▼
Lookup Subscriber
       │
       ▼
Subscriber ID
```

The Lookup operation enriches the transaction records with subscriber information.

---

# 4️⃣ Get Subscriber ID

## Component

```text
DER Get Subscriber ID
```

After the Lookup operation, a **Derived Column Transformation** is used to process the Subscriber ID.

```text
Lookup Output
      │
      ▼
DER Get Subscriber ID
      │
      ▼
Processed Subscriber ID
```

This prepares the Subscriber ID for the final transaction record.

---

# 5️⃣ Calculate SNR and TAC

## Component

```text
DER Calculate SNR and TAC
```

A **Derived Column Transformation** is used to calculate additional telecom-related values.

The transformation calculates:

- **SNR**
- **TAC**

### Calculation Flow

```text
Clean Transaction
       │
       ▼
Subscriber ID
       │
       ▼
Calculate SNR
       │
       ▼
Calculate TAC
       │
       ▼
Final Transformed Record
```

---

# 🧹 Data Cleaning

The ETL pipeline performs data-cleaning operations before loading the final records.

The main cleaning operation is:

### Blank Values → NULL

```text
Raw Data

""

  ↓

NULL
```

This ensures that missing values are represented consistently in SQL Server.

---

# 🔎 Lookup Transformation

The Lookup Transformation enriches the raw transaction data using subscriber information.

```text
Raw Transaction
       │
       ▼
LKP Subscriber ID
       │
       ▼
Subscriber Information
       │
       ▼
Enriched Transaction
```

### Purpose

The Lookup allows the ETL pipeline to:

- Find matching subscribers.
- Retrieve Subscriber IDs.
- Enrich transaction records.
- Prepare the data for further transformations.

---

# 🧮 Derived Column Transformations

The project uses multiple **Derived Column Transformations**.

### Derived Columns

| Component | Purpose |
|---|---|
| `DER - Replace Blank with Null` | Replace blank values with NULL |
| `DER Get Subscriber ID` | Process Subscriber ID |
| `DER Calculate SNR and TAC` | Calculate SNR and TAC |

---

# 📊 SNR and TAC Calculation

The project calculates two telecom-related metrics:

```text
SNR
TAC
```

These calculations are performed using a Derived Column Transformation.

```text
Transaction Data
       │
       ▼
Clean Data
       │
       ▼
Subscriber ID
       │
       ▼
Calculate SNR
       │
       ▼
Calculate TAC
       │
       ▼
Final Data
```

---

# 🗄️ Data Loading

## Component

```text
OLEDB DEST Load Transaction
```

After all transformations are completed, the final records are loaded into SQL Server.

### Loading Process

```text
Transformed Data
       │
       ▼
OLE DB Destination
       │
       ▼
SQL Server
```

The destination contains the final cleaned and transformed transaction data.

---

# ⚠️ Error Handling

The ETL pipeline includes error handling using **SSIS Error Output**.

## Error Destination

```text
OLEDB DEST ERROR Destination Outputs
```

Records that fail during the loading process can be redirected to an error destination.

### Error Flow

```text
                 OLE DB Destination
                        │
              ┌─────────┴─────────┐
              │                   │
              ▼                   ▼
       Successful Data       Error Records
              │                   │
              ▼                   ▼
         SQL Server          Error Table
```

### Benefits

- Prevents failed records from being lost.
- Allows error records to be reviewed.
- Improves ETL reliability.
- Helps with data-quality monitoring.
- Separates successful and failed records.

---

# 📋 SSIS Components

| # | Component | Type | Purpose |
|---|---|---|---|
| 1 | `FF SRC Read Transaction` | Flat File Source | Extract telecom transaction data |
| 2 | `OLE DB Destination` | OLE DB Destination | Load source data into SQL Server |
| 3 | `DER - Replace Blank with Null` | Derived Column | Replace blank values with NULL |
| 4 | `LKP Subscriber ID` | Lookup | Retrieve Subscriber ID |
| 5 | `DER Get Subscriber ID` | Derived Column | Process Subscriber ID |
| 6 | `DER Calculate SNR and TAC` | Derived Column | Calculate SNR and TAC |
| 7 | `OLEDB DEST Load Transaction` | OLE DB Destination | Load transformed transaction data |
| 8 | `OLEDB DEST ERROR Destination Outputs` | OLE DB Destination | Store failed records |

---

# 🧩 Complete Transformation Pipeline

```text
┌──────────────────────────────┐
│ FF SRC Read Transaction      │
│      Flat File Source        │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│ DER - Replace Blank with     │
│           Null               │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│      LKP Subscriber ID       │
│           Lookup             │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│    DER Get Subscriber ID     │
│       Derived Column         │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│  DER Calculate SNR and TAC   │
│       Derived Column         │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│  OLEDB DEST Load Transaction │
│       OLE DB Destination     │
└──────────────┬───────────────┘
               │
          ┌────┴────┐
          │         │
          ▼         ▼
     Successful   Errors
       Records    Records
          │         │
          ▼         ▼
     SQL Server  Error Table
```

---

# 🛠️ Technologies

The project uses:

| Technology | Usage |
|---|---|
| **SSIS** | ETL development |
| **SQL Server** | Data storage |
| **Visual Studio** | SSIS development environment |
| **SSDT** | SQL Server Data Tools |
| **SQL** | Database operations |
| **TXT / CSV** | Source data |

---

# 📁 Project Structure

```text
Telecom-ETL/
│
├── SSIS Project/
│   │
│   ├── Packages/
│   │   └── Telecom_ETL.dtsx
│   │
│   ├── Connection Managers/
│   │
│   └── Project Files/
│
├── Data/
│   │
│   ├── Transactions.txt
│   ├── Subscribers.txt
│   └── Other_Source_Files.csv
│
├── SQL/
│   │
│   └── Database_Scripts.sql
│
├── Screenshots/
│   │
│   ├── Control_Flow.png
│   └── Data_Flow.png
│
└── README.md
```

---

# 🚀 How to Run

## Prerequisites

Before running the project, install:

- Microsoft Visual Studio
- SQL Server
- SQL Server Integration Services
- SQL Server Data Tools (SSDT)

---

## 1. Clone the Repository

```bash
git clone <YOUR-REPOSITORY-URL>
```

Navigate to the project:

```bash
cd Telecom-ETL
```

---

## 2. Open the SSIS Project

Open the SSIS solution using Visual Studio.

Open the:

```text
.sln
```

file or the SSIS project directly.

---

## 3. Configure the Source File

Open the Flat File Connection Manager and configure the correct path for the TXT/CSV file.

Example:

```text
Data/
└── Transactions.txt
```

---

## 4. Configure SQL Server

Configure the OLE DB Connection Manager.

Make sure the following settings are correct:

```text
Server Name
Database Name
Authentication
Username
Password
Target Tables
```

---

## 5. Verify the Data Flow

Make sure the Data Flow contains:

```text
Flat File Source
      ↓
Replace Blank with NULL
      ↓
Lookup Subscriber ID
      ↓
Get Subscriber ID
      ↓
Calculate SNR and TAC
      ↓
OLE DB Destination
```

---

## 6. Execute the Package

Run the SSIS package from Visual Studio.

The package will execute the following steps:

```text
Extract
   ↓
Clean
   ↓
Lookup
   ↓
Transform
   ↓
Calculate
   ↓
Load
   ↓
Handle Errors
```

---

## 7. Verify SQL Server

After execution, verify the target SQL Server tables.

Check:

- Number of loaded records.
- Subscriber IDs.
- SNR values.
- TAC values.
- NULL values.
- Error records.

---

# 📊 Data Quality

Data quality is an important part of the ETL process.

The pipeline handles data-quality issues by:

- Replacing blank values with `NULL`.
- Enriching records using Lookup.
- Processing Subscriber IDs.
- Calculating required values.
- Redirecting failed records.
- Separating successful and failed records.

---

# 🔐 Connection Configuration

> **Important:** Do not commit passwords, connection strings containing credentials, or other sensitive information to GitHub.

Use environment-specific configuration for database connections.

Example:

```text
Server: YOUR_SERVER
Database: YOUR_DATABASE
Authentication: YOUR_AUTHENTICATION
```

---

# 📈 ETL Pipeline Summary

```text
                    RAW DATA
                       │
                       ▼
                ┌─────────────┐
                │ TXT / CSV   │
                └──────┬──────┘
                       │
                       ▼
                    EXTRACT
                       │
                       ▼
              ┌─────────────────┐
              │ Flat File Source │
              └────────┬────────┘
                       │
                       ▼
                   TRANSFORM
                       │
          ┌────────────┼────────────┐
          │            │            │
          ▼            ▼            ▼
       Replace       Lookup      Calculate
       Blank          ID         SNR & TAC
          │            │            │
          └────────────┼────────────┘
                       │
                       ▼
                      LOAD
                       │
                       ▼
               ┌──────────────┐
               │  SQL Server  │
               └──────┬───────┘
                      │
                ┌─────┴─────┐
                ▼           ▼
             Success       Error
                │           │
                ▼           ▼
           Main Table   Error Table
```

---

# 🎯 Key Features

- ✅ TXT/CSV data extraction
- ✅ Flat File Connection Manager
- ✅ SSIS Control Flow
- ✅ SSIS Data Flow
- ✅ Data Cleaning
- ✅ Blank-to-NULL transformation
- ✅ Lookup Transformation
- ✅ Subscriber ID enrichment
- ✅ Derived Column transformations
- ✅ SNR calculation
- ✅ TAC calculation
- ✅ SQL Server loading
- ✅ Error Output handling
- ✅ Error record storage
- ✅ Data quality management

---

# 📚 Skills Demonstrated

This project demonstrates practical skills in:

- ETL Development
- SQL Server Integration Services
- SQL Server
- Data Extraction
- Data Transformation
- Data Cleaning
- Data Integration
- Flat File Processing
- Lookup Transformation
- Derived Column Transformation
- OLE DB Destination
- Error Handling
- Data Quality
- ETL Pipeline Design

---

# 🔮 Future Improvements

Possible future improvements include:

- Add more data-validation rules.
- Add logging for package execution.
- Add Row Count transformations.
- Add automated data-quality reports.
- Implement incremental loading.
- Add SSIS parameters and environments.
- Add configuration-based file paths.
- Add automated deployment.
- Create a reporting layer using Power BI.
- Add monitoring and failure notifications.

---

# 🏆 Project Outcome

The final result is a complete SSIS ETL pipeline that transforms raw telecom transaction data into clean and enriched data stored in SQL Server.

```text
Raw Telecom Data
       ↓
Extraction
       ↓
Data Cleaning
       ↓
Subscriber Lookup
       ↓
Subscriber ID Processing
       ↓
SNR & TAC Calculation
       ↓
SQL Server Loading
       ↓
Error Handling
       ↓
Clean Telecom Data
```

---

# 👨‍💻 Author

## Mohamed Nasr

**Data Engineering / SQL / SSIS Project**

---

# ⭐ Project Summary

This project demonstrates how **SQL Server Integration Services (SSIS)** can be used to build a practical Telecom ETL pipeline for extracting, cleaning, transforming, enriching, and loading data into SQL Server.

---
