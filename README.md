# TaskNet: Energy-Aware Task Manager ⚡

TaskNet is a web app design that helps students decide **what to do right now**. It recommends tasks based on the student's **energy level** (high, medium or low), **free time** and **task priority**, instead of just listing everything due.

Team project for **Software Implementation Systems (CS3809)** at Umm Al-Qura University (Fall 2026). It was built at prototype level over **3 Agile sprints** by a team of 8.

![What to Do Now dashboard](mockups/what-to-do-now.png)

## Features

| Feature | What it does |
|---|---|
| **Smart task entry** | Add tasks with priority, deadline, estimated time and the energy each one needs |
| **"What to Do Now?" dashboard** | Ranks your tasks by priority, deadline, duration and your current energy |
| **Micro-Wins filter** | Shows only short, low-energy tasks (15 minutes or less) for tired days |
| **Calendar sync** | Connects Google or Outlook Calendar and finds your free time gaps |
| **Task analytics** | Charts of completed tasks by energy level and priority, to track your productivity |

| Connect calendar | Micro-Wins | Task analytics |
|---|---|---|
| ![](mockups/connect-calendar.png) | ![](mockups/micro-wins.png) | ![](mockups/task-analytics.png) |

## How we worked: Agile / Scrum

We planned the work as a product backlog of **10 user stories (47 story points)** across three sprints, then reviewed and tested each sprint before planning the next.

| Sprint | User stories | Points |
|---|---|---|
| **Sprint 1** | Registration & profile · Smart task entry · Core matching algorithm (calendar integration moved to Sprint 2) | 16 done |
| **Sprint 2** | Calendar integration · "What to Do Now?" dashboard · Micro-Wins filter | 16 done |
| **Sprint 3** | Task analytics · System testing & bug fixes · UI improvements · Final prototype | 15 done |

Each sprint report included the backlog, user stories, release planning, architecture, database design, UI mockups, test cases, regression tests and a retrospective.

Example user story:

> *As a student, I want to view a dedicated "What to Do Now?" dashboard displaying ranked task recommendations so that I can immediately select the best task without manual filtering.*

## Design

**3-tier architecture:** a web client, a REST API backend (auth, task logic, the recommendation engine, the Micro-Wins filter and the calendar service) and a relational database connected to external calendar APIs.

| Architecture | Use case diagram |
|---|---|
| ![](docs/architecture.png) | ![](docs/use-case-diagram.png) |

**Database:** a relational (SQL) design with four tables: `Users`, `Tasks`, `User_Schedule` and `User_Energy`.

| ER diagram | Relational schema |
|---|---|
| ![](docs/er-diagram.png) | ![](docs/relational-schema.png) |

![Student journey across the three sprints](mockups/student-journey.png)

## What I learned

- Working in Agile sprints as a team of eight
- Writing user stories with story points, and planning, reviewing and running retrospectives for each sprint
- Designing a 3-tier architecture, a REST API and a relational database
- Writing test cases and regression tests

## Team

Team #6: Sahar Hawsawi, Daniah Hadi, Ethar Tamim, Jana Alsubhi, Lamar Batouk, Fatmah Alruwais, Elan Albishri, Jana Qurbi.
Instructor: Dr. Basma Alsenani.

> TaskNet was built as a prototype (designs and mockups), not as working code.
