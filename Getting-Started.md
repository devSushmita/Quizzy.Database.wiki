# 🚀 Getting Started

This guide helps you quickly set up the **Quizzy** database using the provided scripts and tools.

## ✅ Prerequisites

Before you begin, make sure you have the following:

* **MySQL Server** (8.x recommended)
* **MySQL Workbench** (GUI for running SQL)
* **PowerShell** (run as administrator)

## 🛠️ Installation Steps

### 1. Install MySQL Server

Download and install MySQL from the official website.
Set the **root user password** as:

StrongPassw0rd@123

### 2. Install MySQL Workbench

Use it to open and execute `.sql` files.

### 3. Clone the Repository

Clone this GitHub repo containing all database scripts:

```bash
git clone https://github.com/devSushmita/Quizzy.Database.git
```

### 4. Run the Setup Script

Open **PowerShell as Administrator**, go to the project root, and run:

```powershell
./Build-Database.ps1
```

This script will:

* Combine all SQL scripts from `/db` (tables, constraints, seeds, etc.)
* Generate a single `output.sql` file in the root directory

### 5. Import the Output SQL

Open **MySQL Workbench**
→ Connect to your MySQL server using `root`
→ Open the `output.sql` file
→ Run it

This will create all required:

* Tables
* Constraints
* Indexes
* Triggers
* Procedures
* Functions
* Events
* Seed Data
