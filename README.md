<h1 align="center">Toad Oracle 18 - Oracle Database Development Suite on Windows 10/11</h1>

<p align="center"><i>Toad Oracle 18 is a desktop tool from Quest Software for developing and administering Oracle databases. It bundles a schema browser, SQL editor, PL/SQL debugger and export wizards in one window, and it is mainly used by DBAs and database developers who spend their day inside Oracle schemas.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2b8a3e?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Toad Oracle 18 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://jokocooper.github.io/toad-oracle-18/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Toad Oracle 18

Toad Oracle 18 is a database development and administration environment for Oracle Database, published by Quest Software as part of the long-running Toad line. What sets it apart from a bare SQL client is that it wraps browsing, editing, debugging and data movement into a single connected workspace instead of making you juggle separate utilities. It is a commercial desktop product aimed at people who work with Oracle professionally rather than casually.

It was built for the Windows desktop, where it reads your saved connection definitions, SQL scripts, PL/SQL source files and export templates from local folders and keeps them in a project-like layout. In practice it sits next to your Oracle client installation and any version control or terminal tools you already use, acting as the graphical front end for the same databases those tools reach.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Network | Network access to the Oracle listener | Low-latency LAN link to the database |
| Storage | 1 GB free disk space | 5 GB free on an SSD |
| Oracle client | Oracle Instant Client 19c or later | Full Oracle Client 21c or later |

## What It Does

* Connects to Oracle databases through saved connection profiles and opens several sessions side by side.
* Browses schemas, tables, views, indexes and stored procedures in a tree you can filter and search.
* Edits and runs SQL in a tabbed editor with syntax highlighting, code completion and result grids.
* Steps through PL/SQL packages and procedures line by line in a debugger with breakpoints and variable watches.
* Exports query results and whole tables to CSV, Excel, INSERT scripts and other formats through guided wizards.
* Compares schema objects between two databases and generates the DDL needed to reconcile them.
* Explains execution plans graphically so you can see where a slow query spends its time.

## Why It's Useful

When you inherit an unfamiliar Oracle schema, the hardest part is often just seeing what is there. A schema browser that lists every table, constraint and procedure in one tree turns that exploration from a sequence of catalog queries into a few clicks, and you can open any object's definition without leaving the window.

Writing and testing PL/SQL is another place where the tool earns its keep. Instead of adding debug print statements and rerunning a script, you set a breakpoint, step through the package and watch variables change as it runs. That shortens the loop between noticing a bug and understanding it.

Export wizards matter when data has to leave the database. Moving a result set into a spreadsheet, generating INSERT statements for a test environment or dumping a table for a colleague are all routine tasks, and having them guided rather than hand-scripted removes a common source of formatting mistakes.

## Getting Started

1. Run the Toad Oracle 18 installer and accept the default install path, then launch the program from the Start menu.
2. On first start, open the connection dialog and enter your database host, port, service name, username and password, then save the connection.
3. Double-click the saved connection to open a session and confirm the status bar shows you are connected.
4. Open the Schema Browser from the toolbar and expand a schema to check that its tables and procedures appear.
5. Click New SQL Editor, type a simple query such as `SELECT * FROM dual`, run it and confirm a result grid comes back.

## Common Tasks

**Find a table you have never seen before.** Open the Schema Browser, select the schema, and type part of the table name into the filter box. The tree narrows as you type, and double-clicking the object opens its definition and data tabs.

**Debug a stored procedure that returns wrong results.** Open the procedure from the Schema Browser, click the debug button, and set a breakpoint on the first line you suspect. Step through execution and watch the variable values update in the debug panel.

**Export a query result to Excel.** Run your query in the SQL Editor, right-click the result grid, and choose Export Dataset. Pick Excel as the format, choose whether to include headers, and confirm the output file path.

**Compare a development schema with production.** Use the Schema Compare wizard, point the source and target at the two connections, and run the comparison. Review the object list and generate the script that would bring the target in line.

## FAQ

### Does Toad Oracle 18 need a separate Oracle client installed?

Yes. Toad relies on Oracle client libraries to reach the database, so install Oracle Instant Client or the full Oracle Client before connecting. The installer will warn you if no client is detected.

### Can I keep several database connections open at once?

You can, and each connection opens its own session with its own editor tabs. Switching between them is a matter of clicking the connection in the project tree, and each session keeps its own transaction state.

### Where does Toad store my saved connections and scripts?

Connection definitions and editor history live in your Windows user profile, while SQL scripts are saved wherever you choose on disk. Backing up that profile folder preserves your connection list after a reinstall.

### Does the PL/SQL debugger require extra database privileges?

Yes. Debugging needs the privileges Oracle grants for the DBMS_DEBUG session, typically arranged by a DBA. Without them you can still edit and compile code, but breakpoints will not take effect.

## Notes

Toad is a registered trademark of Quest Software. Oracle and PL/SQL are trademarks of Oracle Corporation. This page describes Toad Oracle 18 for Windows and is not affiliated with or endorsed by either company.