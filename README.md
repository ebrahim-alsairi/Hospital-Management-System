# Hospital Management System

A Java Swing desktop application that models the daily work of a hospital, from booking an appointment to billing and discharge. Each account sees only the screens its job requires, and refused attempts are written to an audit trail.

Built as a four-person group project at Asia Pacific University (APU), Malaysia.

![Administrator dashboard](docs/screenshots/admin-dashboard.png)

## Objectives

- Apply object-oriented design to a realistic, multi-role system.
- Enforce access control at the point where a screen is opened, not only by hiding menu items.
- Store all data in plain text files, without a database.

## Features

| Area | What it does |
| --- | --- |
| Access control | Patient, Doctor, Nurse, Medical Manager and Admin Staff accounts, with 12 job profiles for admin staff such as Reception, Pharmacy and Billing |
| Sign-in | Username lockout after 3 failed attempts, and account activation and deactivation |
| Appointments | Booking against doctor rosters, rescheduling, check-in and a waiting list |
| Clinical work | Assessments, vital signs, prescriptions, and lab and imaging requests |
| Operations | Wards and beds, emergency triage, housekeeping, asset maintenance and security |
| Finance | Billing, rates, insurance networks and a financial overview |
| Reporting | Clinical activity, revenue, doctor performance and asset reports, with text export |
| Audit trail | Records key actions and denied access attempts |
| Interface | English, Malay and Chinese text, accessibility options and a built-in help assistant |

## Screenshots

All names and records shown are generated demo data.

| Book an appointment | Patient journey |
| --- | --- |
| ![Book an appointment](docs/screenshots/book-appointment.png) | ![Patient journey](docs/screenshots/patient-journey.png) |

| Doctor workload | Audit trail with denied attempts |
| --- | --- |
| ![Doctor workload](docs/screenshots/doctor-workload.png) | ![Audit trail](docs/screenshots/audit-trail.png) |

## Technologies

- Java, with Swing for the interface
- UTF-8 text files for storage
- No external libraries

## Folder structure

```text
src/com/hms/
  Main.java      application entry point
  gui/           windows, panels and theme
  model/         users, appointments, billing and other entities
  service/       business rules and persistence for each entity
  security/      the central access control check
  report/        report generators
  chatbot/       built-in help assistant
  i18n/          English, Malay and Chinese text
  util/          file storage, validation and demo data
test/com/hms/    test suites, with a small custom test harness
data/            created at run time and kept out of Git
docs/            screenshots
```

## Installation

You need a JDK. The project was last checked with Java 21.

**Linux or macOS**

```bash
git clone https://github.com/ebrahim-alsairi/Hospital-Management-System.git
cd Hospital-Management-System
mkdir -p out
javac -encoding UTF-8 -d out $(find src test -name "*.java")
cp src/com/hms/i18n/*.properties out/com/hms/i18n/
```

**Windows (PowerShell)**

```powershell
git clone https://github.com/ebrahim-alsairi/Hospital-Management-System.git
cd Hospital-Management-System
New-Item -ItemType Directory -Force out | Out-Null
javac -encoding UTF-8 -d out (Get-ChildItem src,test -Recurse -Filter *.java).FullName
Copy-Item src/com/hms/i18n/*.properties out/com/hms/i18n/
```

You can also open the folder in a Java IDE, mark `src` as the source folder, and run `com.hms.Main`.

## Usage

Fill the empty `data/` folder with fictional demo records, then start the application:

```bash
java -cp out com.hms.util.DemoDataSeeder
java -cp out com.hms.util.SeedDemoData
java -cp out com.hms.Main
```

| Role | Username | Password |
| --- | --- | --- |
| System Administrator | `admin` | `admin123` |
| Medical Manager | `drtanwm` | `manager123` |
| Doctor | `drlimsh` | `doctor123` |
| Patient | `ahmadzul` | `patient123` |

These accounts exist only in the generated demo data.

## Tests

```bash
java -cp out com.hms.test.RunAllTests
```

This runs 418 checks on persistence, robustness and full workflows in a temporary folder, so it does not touch `data/`. All 418 pass on Java 21.

## Security notes and limitations

- Passwords are stored as plain text in the local data files. This is a demo limitation and is not suitable for real use.
- The application runs on one computer and does not support several users writing at the same time.
- Do not enter real patient information.

## Future improvements

- Hash passwords with a salted algorithm such as bcrypt or Argon2.
- Replace the text files with a relational database.
- Add a Maven or Gradle build and run the tests automatically on each push.
- Move the tests to JUnit.

## Authors

**Ebrahim Al Sairi**, Cybersecurity undergraduate at Asia Pacific University (APU), Malaysia, with three project teammates

[GitHub](https://github.com/ebrahim-alsairi) · [LinkedIn](https://linkedin.com/in/ebrahim-al-siri-3a5a8b41b)
