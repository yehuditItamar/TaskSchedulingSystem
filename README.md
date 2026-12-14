# Project Scheduling System

A desktop application for project planning and scheduling, developed as part of an academic Computer Science project.

The system helps project managers organize project tasks, manage dependencies, assign engineers, track milestones, and visualize the project schedule using a Gantt chart.

## Features

### Project Management
- Initialize and manage project data.
- Define project start and end dates.
- Manage the project lifecycle: Planning, Scheduling, Execution, and Completion.
- Track the current project date.

### Task Management
- Create, update, and delete tasks.
- Define task descriptions, duration, complexity, and deliverables.
- Set task dependencies and scheduling constraints.
- Track task status, estimated dates, deadlines, and completion dates.
- Assign tasks to engineers.

### Engineer Management
- Create and manage engineer profiles.
- Define engineer experience levels and costs.
- Assign tasks according to engineer qualifications.
- Allow engineers to view and update their assigned tasks and mark them as completed.

### Milestone Management
- Organize project tasks into milestones.
- Track milestone status and progress.
- View milestone schedules and deadlines.

### Gantt Chart
- Visualize project tasks and milestones on a timeline.
- Display scheduled durations and deadlines.
- Identify tasks that are overdue or have passed their scheduled dates.

## Architecture

The application follows a **Three-Tier Architecture**, separating the presentation, business logic, and data access layers.

| Layer | Project | Responsibility |
|---|---|---|
| Presentation Layer | PL | WPF desktop user interface |
| Business Logic Layer | BL | Business rules, scheduling logic, and validation |
| Data Access Layer | DalFacade, DalXml, DalList | Data access abstractions and storage implementations |

The Data Access Layer includes two implementations:
- **DalXml** – persists application data in XML files.
- **DalList** – stores data in in-memory collections.

The active data access implementation is selected through the DAL configuration file.

## Technologies

- **Language:** C#
- **Framework:** .NET 7
- **UI:** Windows Presentation Foundation (WPF)
- **Data Storage:** XML
- **Architecture:** Three-Tier Architecture
- **Testing:** Dedicated projects for Business Logic and Data Access testing

## Project Structure

```text
├── BL/             # Business Logic Layer
├── BlTest/         # Business Logic tests
├── DalFacade/      # Data Access interfaces and models
├── DalList/        # In-memory data access implementation
├── DalXml/         # XML-based data access implementation
├── DalTest/        # Data Access tests
├── PL/             # WPF Presentation Layer
├── Stage0/         # Initial project stage
├── xml/            # XML configuration and data files
└── README.md
```

## Getting Started

### Prerequisites
- Windows
- Visual Studio 2022
- .NET 7 SDK

### Running the Application

1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```
2. Open the solution file in Visual Studio:
   `dotNet5784_1944_7210.sln`
3. Set the `PL` project as the startup project.
4. Build and run the solution.

## Academic Context

This project was developed as part of an academic Computer Science course and focuses on implementing a layered software architecture, object-oriented programming, data access abstractions, and project scheduling concepts.
