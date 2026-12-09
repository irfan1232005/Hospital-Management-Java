# Hospital Management System (Java)

A beginner-level desktop application developed as a university project while learning **Object-Oriented Programming (OOP) in Java**.

The project simulates the day-to-day data management activities of a hospital. It provides a graphical interface for managing patients, doctors, hospital staff, beds, ambulances, and administrative authorities.

## Features

- **Login screen** — basic login interface for accessing the application.
- **Dashboard** — central navigation to the different management sections.
- **Patient management** — admit patients, view admitted and discharged patients, and manage patient information.
- **Doctor management** — view doctors by department and add doctor records.
- **Staff management** — add and view hospital staff by role.
- **Bed status** — view ward and bed availability.
- **Ambulance status** — monitor ambulance availability and operational status.
- **Reports** — access the reports section.
- **Authority management** — manage hospital administration and authority records.
- **Local data persistence** — application data is saved locally using Java object serialization.

## Technologies Used

- **Java**
- **Java Swing** — graphical user interface
- **Java AWT** — UI layout and event handling
- **Java Serialization** — local data storage

## Project Structure

The source files are organized in the `com.hospital.management` Java package.

| File / Class | Responsibility |
|---|---|
| `LoginFrame.java` | Login window and application entry point |
| `MainDashboard.java` | Main application window and navigation |
| `HospitalData.java` | Central data management and persistence |
| `Person.java` | Common person-related model |
| `Patient.java` | Patient information and records |
| `Doctor.java` | Doctor information |
| `Staff.java` | Hospital staff information |
| `Bed.java` | Ward and bed information |
| `Ambulance.java` | Ambulance information and status |
| `Authority.java` | Hospital authority information |
| `PatientPanel.java` | Patient management interface |
| `DoctorPanel.java` | Doctor management interface |
| `StaffPanel.java` | Staff management interface |
| `BedStatusPanel.java` | Bed availability interface |
| `AmbulancePanel.java` | Ambulance status interface |
| `ReportsPanel.java` | Reports interface |
| `AuthorityPanel.java` | Authority management interface |
| `HomePanel.java` | Dashboard home screen |
| `*Dialog.java` | Dialog windows for adding or managing records |

## Getting Started

### Prerequisites

- Java Development Kit (JDK) installed
- A Java-compatible operating system

The source uses standard Java Swing/AWT and Java language features such as lambdas and streams. A modern JDK is recommended.

### Clone the repository

```bash
git clone https://github.com/irfan1232005/Hospital-Management-Java.git
cd Hospital-Management-Java
```

### Compile

Run the following command from the repository root:

```bash
mkdir -p out
javac -d out *.java
```

### Run

```bash
java -cp out com.hospital.management.LoginFrame
```

If the project is opened in an IDE such as IntelliJ IDEA, Eclipse, or NetBeans, import the source files into a Java project and run `LoginFrame.java`.

## Demo Login

The current source code contains the following hard-coded demo credentials:

| Field | Value |
|---|---|
| Username | `admin` |
| Password | `admin123` |

These credentials are intended only for demonstrating this beginner project. They are not suitable for a real hospital system.

## Data Storage

The application stores its data in a local file named `hospital_data.dat` using Java serialization. The file is created in the application's working directory when data is saved.

Keep this file if you want to retain the data between runs. Back it up before deleting or replacing it.

The application also initializes sample hospital records when no saved data file is available.

## Learning Objectives

This project was created to practice fundamental Object-Oriented Programming concepts, including:

- Classes and objects
- Inheritance
- Encapsulation
- Object relationships
- Constructors and methods
- Collections and data handling
- Event-driven programming with Java Swing
- File handling and object serialization

## Project Scope

This is an educational, beginner-level project developed for learning and demonstrating Java OOP concepts. It is **not a production-ready hospital information system** and should not be used to store real patient or confidential medical information. The current implementation uses local serialized storage and hard-coded demo login credentials.

## Author

**Md. Irfanur Rahman**

- GitHub: [@irfan1232005](https://github.com/irfan1232005)

## License

No license has been specified for this repository. Unless a license is added, the project remains subject to the default copyright rules.
