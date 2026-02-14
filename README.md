# MediTrack Clinic & Appointment Management System

MediTrack is a console-based Java application for managing doctors, patients, appointments, and billing.

##Assignment Details
Name - Sayantan Brahma
Email - sayantan.brahma92@gmail.com

## Features
- Add and manage doctors and patients
- Create and view appointments
- Generate bills
- AI-based doctor recommendation (rule-based)
- CSV import/export for persistence

## Project Structure
- `src/main/java/com/airtribe/meditrack/` - Application source
- `src/main/java/com/airtribe/meditrack/test/` - Manual test runner
- `docs/` - Documentation (setup, JVM report, design decisions)

## Prerequisites
- Java JDK 17+ (see `docs/Setup_Instructions.md`)

## Build and Run

### Compile (PowerShell)
```powershell
cd  <drive path>\Java Assignment - Sayantan Brahma
javac -d out (Get-ChildItem -Recurse src -Filter *.java | ForEach-Object { $_.FullName })
java -cp out com.airtribe.meditrack.Main
```

### Run
```powershell
cd  <drive path>\Java Assignment - Sayantan Brahma
javac -d out (Get-ChildItem -Recurse src -Filter *.java | ForEach-Object { $_.FullName })
java -cp out com.airtribe.meditrack.Main
```

### Run with CSV load
```powershell
cd  <drive path>\Java Assignment - Sayantan Brahma
javac -d out (Get-ChildItem -Recurse src -Filter *.java | ForEach-Object { $_.FullName })
java -cp out com.airtribe.meditrack.Main --loadData
```

## Manual Tests
Run the manual test runner:
```powershell
cd  <drive path>\Java Assignment - Sayantan Brahma
java -cp out com.airtribe.meditrack.test.TestRunner
```

## Documentation
- Setup: `docs/Setup_Instructions.md`
- JVM report: `docs/JVM_Report.md`
- Design decisions: `docs/Design_Decisions.md`

