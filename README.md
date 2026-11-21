# Schedule Manager

A desktop **schedule management system** built with **Java Swing**, designed to organize student groups, teachers, classrooms, and lessons through a graphical interface.

## 📋 About the Project

Schedule Manager is a Java desktop application for creating and managing an educational timetable.

It provides separate screens for managing groups, teachers, classrooms, and lessons, with built-in checks to prevent scheduling conflicts and ensure that classrooms have enough seats for assigned groups. All records are stored locally in CSV files.

## ✨ Features

- Manage student groups, teachers, and classrooms
- Add, edit, and remove scheduled lessons
- Assign groups, teachers, classrooms, days, and time slots
- Detect scheduling conflicts involving:
  - Groups with overlapping lessons
  - Teachers assigned to multiple lessons at the same time
  - Classrooms booked for overlapping lessons
- Check classroom seating capacity against group size
- View the complete lesson schedule
- Filter the schedule by group and day
- Save and load data using CSV files
- Display the current date, time, and activity status
- Show an inactivity warning after 15 seconds and automatically close the application after 30 seconds of inactivity
- Navigate between management screens using a Swing interface

## 🛠️ Technologies Used

- **Java**
- **Java Swing** for the desktop GUI
- **IntelliJ IDEA GUI Designer** for `.form` layouts
- **CSV files** for local data persistence

## 🗂️ Project Structure

```text
ScheduleManager/
├── data/
│   ├── audiences.csv
│   ├── groups.csv
│   ├── lessons.csv
│   └── teachers.csv
├── src/com/
│   ├── forms/       # Management screens and schedule viewer
│   ├── images/      # Application icon
│   ├── main/        # Application entry point and main menu
│   └── service/     # CSV storage and inactivity timer
└── LabWork5.iml
```

## 🖼️ Screenshots

### Main Menu
<img width="1004" height="552" alt="image" src="https://github.com/user-attachments/assets/63aa7cf8-6c24-4fdf-b5f6-b03b5c50cb1f" />

### Manage Groups
<img width="1004" height="552" alt="image" src="https://github.com/user-attachments/assets/a0c76589-0af6-4c93-96ba-5388c38ee3dd" />

### Manage Teachers
<img width="1004" height="554" alt="image" src="https://github.com/user-attachments/assets/a15d0848-481a-4436-9163-eb6a18ece10f" />

### Manage Audiences
<img width="1004" height="554" alt="image" src="https://github.com/user-attachments/assets/bc77efa6-6464-4373-bbe5-6c24e88d0a40" />

### Manage Lessons
<img width="1004" height="551" alt="image" src="https://github.com/user-attachments/assets/49a122bb-6841-45f8-ae2b-80abd61a3818" />

### Show Schedule
<img width="1004" height="555" alt="image" src="https://github.com/user-attachments/assets/7d316268-7a2c-4542-b6a7-b72ad6393c29" />

## 🚀 Getting Started

### Clone the repository

```bash
git clone https://github.com/Konnzy/ScheduleManager.git
cd ScheduleManager
```

### Run the application

1. Open the cloned project in **IntelliJ IDEA**.
2. Configure a Java SDK for the project.
3. Ensure IntelliJ IDEA's Swing UI Designer support is available for the included `.form` files.
4. Run **`src/com/main/MainApp.java`**.
5. Use the main menu to manage records or display the schedule.

> Run the application with the repository root as the working directory. The application reads and writes CSV data in the relative `data/` folder and loads its icon from `src/com/images/icon.png`.

## 🕹️ How to Use

1. Open **Manage Groups**, **Manage Teachers**, and **Manage Audiences** to set up the necessary records.
2. Open **Manage Lessons** to choose a group, teacher, classroom, day, and time slot.
3. Add or edit a lesson. The application checks for scheduling conflicts and classroom capacity.
4. Open **Show Schedule** to view all lessons or filter them by group and day.
5. Changes are saved locally to CSV files.

## 💾 Data Storage

The application uses four files in the `data/` directory:

| File | Purpose |
| --- | --- |
| `groups.csv` | Student group information |
| `teachers.csv` | Teacher information |
| `audiences.csv` | Classroom information and seating capacity |
| `lessons.csv` | Scheduled lessons |

No external database is required.
