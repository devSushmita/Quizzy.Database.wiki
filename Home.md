<html>
<body>
<p>Welcome to the official developer documentation for <strong>Quizzy.Database</strong>, the core MySQL database powering the <a href="https://github.com/devSushmita">Quizzy</a> quiz platform.</p>
<p>This repository provides a modular and production-ready database schema that supports user management, quiz creation, topic management, quiz attempts, scoring, and auditing - all driven by robust SQL components and automation scripts.</p>
<h2>📦 What's in This Repository?</h2>
<p>The repository includes:</p>
<ul>
<li>
<p>📁 <code inline="">db/</code> folder containing:</p>
<ul>
<li>
<p><code inline="">tables/</code> – DDL scripts for creating normalized tables</p>
</li>
<li>
<p><code inline="">seeds/</code> – SQL files to prepopulate reference and test data</p>
</li>
<li>
<p><code inline="">constraints/</code> – Primary key, Foreign key and check constraints</p>
</li>
<li>
<p><code inline="">indexes/</code> – Indexing scripts for performance optimization</p>
</li>
<li>
<p><code inline="">procs/</code> – Business logic encapsulated in SPs</p>
</li>
<li>
<p><code inline="">functions/</code> – Custom utility SQL functions</p>
</li>
<li>
<p><code inline="">events/</code> – Scheduled and recurring DB events</p>
</li>
</ul>
</li>
<li>
<p>🛠️ <code inline="">Build-Database.ps1</code>:<br>
A PowerShell script for automated setup - runs all SQL scripts in correct order to build and initialize the full database instance.</p>
</li>
</ul>
<hr>
<h2>📚 Wiki Contents</h2>

Page | Description
-- | --
[Getting Started](https://github.com/devSushmita/Quizzy.Database/wiki/Getting-Started) | How to set up the database using the scripts or PowerShell
[Database Schema](https://github.com/devSushmita/Quizzy.Database/wiki/Database-Schema) | Overview of the schema and ER diagram
[Data Dictionary]() | Column-level documentation for each table
[Stored Procedures]() | List and usage of all stored procedures
[Functions & Events]() | Utility functions and event-based operations
[Migrations & Versioning]() | How to manage schema evolution
[Sample Queries]() | Useful queries for developers and testers
[Design Decisions]() | Key architectural choices and performance considerations
[Contributing]() | Guidelines for contributing schema changes


<hr>
<h2>🚀 Features at a Glance</h2>
<ul>
<li>
<p>✅ Modular script-based setup</p>
</li>
<li>
<p>✅ Well-structured table definitions with enforced constraints</p>
</li>
<li>
<p>✅ Procedural encapsulation via stored procedures &amp; functions</p>
</li>
<li>
<p>✅ Automated setup with <code inline="">Build-Database.ps1</code></p>
</li>
<li>
<p>✅ Seed data for immediate testing</p>
</li>
<li>
<p>✅ Support for auditing and scheduled events</p>
</li>
</ul>
<hr>
<h2>🧩 Related Components</h2>
<blockquote>
<p><strong>Quizzy.Database</strong> is one part of the Quizzy system. It is designed to integrate smoothly with future service layers and frontends.</p>
</blockquote>
<hr>
<p>Would you like me to move on to writing the <strong>Getting Started</strong> page next, explaining how to use your PowerShell script and SQL files?</p></body></html><!--EndFragment-->
</body>
</html>Perfect! Based on your clarification, here’s a refined and accurate **Home** page for your GitHub Wiki that reflects the full purpose and structure of your `Quizzy.Database` project:

---

## 🧠 Quizzy.Database - Developer Wiki

Welcome to the official developer documentation for **Quizzy.Database**, the core MySQL database powering the [[Quizzy](https://github.com/devSushmita)](https://github.com/devSushmita) quiz platform.

This repository provides a modular and production-ready database schema that supports user management, quiz creation, topic management, quiz attempts, scoring, and auditing—all driven by robust SQL components and automation scripts.

---

## 📦 What's in This Repository?

The repository includes:

* 📁 `db/` folder containing:

  * `tables/` – DDL scripts for creating normalized tables
  * `seeds/` – SQL files to prepopulate reference and test data
  * `constraints/` – Foreign key and check constraints
  * `indexes/` – Indexing scripts for performance optimization
  * `stored_procedures/` – Business logic encapsulated in SPs
  * `functions/` – Custom utility SQL functions
  * `events/` – Scheduled and recurring DB events
  * `triggers/` – Automatic actions on insert/update/delete

* 🛠️ `Build-Database.ps1`:
  A PowerShell script for automated setup—runs all SQL scripts in correct order to build and initialize the full database instance.

---

## 📚 Wiki Contents

| Page                                       | Description                                                |
| ------------------------------------------ | ---------------------------------------------------------- |
| [[Getting Started](https://chatgpt.com/c/Getting-Started)](Getting-Started)         | How to set up the database using the scripts or PowerShell |
| [[Database Schema](https://chatgpt.com/c/Database-Schema)](Database-Schema)         | Overview of the schema and ER diagram                      |
| [[Data Dictionary](https://chatgpt.com/c/Data-Dictionary)](Data-Dictionary)         | Column-level documentation for each table                  |
| [[Stored Procedures](https://chatgpt.com/c/Stored-Procedures)](Stored-Procedures)     | List and usage of all stored procedures                    |
| [[Functions & Events](https://chatgpt.com/c/Functions-and-Events)](Functions-and-Events) | Utility functions and event-based operations               |
| [[Migrations & Versioning](https://chatgpt.com/c/Migrations)](Migrations)      | How to manage schema evolution                             |
| [[Sample Queries](https://chatgpt.com/c/Sample-Queries)](Sample-Queries)           | Useful queries for developers and testers                  |
| [[Design Decisions](https://chatgpt.com/c/Design-Decisions)](Design-Decisions)       | Key architectural choices and performance considerations   |
| [[Contributing](https://chatgpt.com/c/Contributing)](Contributing)               | Guidelines for contributing schema changes                 |

---

## 🚀 Features at a Glance

* ✅ Modular script-based setup
* ✅ Well-structured table definitions with enforced constraints
* ✅ Procedural encapsulation via stored procedures & functions
* ✅ Automated setup with `Build-Database.ps1`
* ✅ Seed data for immediate testing
* ✅ Support for auditing and scheduled events

---

## 🧩 Related Components

> **Quizzy.Database** is one part of the Quizzy system. It is designed to integrate smoothly with **Quizzy.API** and other future service layers and microservices.
