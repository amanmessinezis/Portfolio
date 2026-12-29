# Azure Cost Tracking Toolkit

## Overview
A command-line Python application developed during my work-based learning at Capacitas. This in-house system automates the monthly process of tracking Azure cloud costs, helping project managers determine how much clients should be charged for virtual machine usage. The toolkit replaces manual operations on Azure Portal, reducing human error and saving significant time.

## 🔧 Key Features
- 📊 **Cost Breakdown**: Generate and view visual summaries of client-specific Azure usage over time.
- 🧠 **Saved Queries and Alerts**: Users can create and save queries and set up alerts. Emailing the alerts was still in development.
- 🔗 **Integration with Azure APIs**: Uses Azure SDK to fetch cost data per client/resource group.
- 🗂 **SQLite-based User Management**: Login and account management using a local database.
- ⏱️ **Query Execution**: Ability to run queries immediately.


![Use case diagram](Diagrams/Use%20Case%20Diagram.jpg)

## 🧱 Architecture
- **Front-end**: Command-line interface with numbered navigation
- **Back-end**: Modular Python classes (e.g. `AccountHandler`, `QueryHandler`, `AlertHandler`) with SQL database interaction
- **Database**: SQLite for storing users, alerts, and query metadata
- **External Services**: Azure SDK, PyInstaller (for packaging)

## 🧪 Testing
- Functional testing was completed across all major use cases, including logins, query generation, database error handling, and Azure connection failures.
- Scalability and non-functional aspects (reliability, performance, and security) were also explored.


## 🧪 Sample Use Case
1. User logs in via CLI
2. Navigates to **Create Query**
3. Selects a client and date range
4. Chooses granularity (e.g. daily, monthly)
5. Saves the query

## 💡 Technologies Used
- **Python**
- **SQLite**
- **Azure SDK for Python**
- **SMTP**
- **PyInstaller**

## 📦 Installation & Setup
> This is a showcase copy and is not expected to run. The API key, Azure subscription ID, client names, account data and compiled `main.exe` have been removed, and `Database.db` contains only empty tables.

## 📄 Documentation
The following documents provide further technical and user detail:
- Design Document
- Implementation Report
- Requirements Specification

## 🏁 Outcome
- 🧩 Used modular, maintainable code
- 🤝 Collaborated across technical and finance teams
- 📈 Enabled accurate monthly billing for Azure cloud resources

## 👤 Author
**Aman Messinezis**  
BSc Computer Science (Professional Pathway)  
Side Of Work Project at **Capacitas**

