# ALX Backend Capstone Project: Task Management API

## Project Overview
This repository contains my **Backend Capstone Project** for the ALX program. The project is a **Task Management API** built using **Django** and **Django REST Framework (DRF)**.  

The API allows users to manage tasks by creating, updating, deleting, and marking tasks as complete or incomplete. This project simulates real-world backend development, including database management, authentication, and API design.

---

## Features (Planned / In Progress)

### Core Features:
- CRUD operations for tasks
- Each task includes:
  - Title
  - Description
  - Due Date
  - Priority Level (Low, Medium, High)
  - Status (Pending / Completed)
- Users can only access and manage their own tasks
- Timestamps for task creation and completion
- Filtering and sorting tasks by status, priority, or due date

### Stretch Goals:
- Task categories (e.g., Work, Personal)
- Recurring tasks
- Notifications for upcoming tasks
- Task history tracking
- Collaborative tasks with shared access

---

## Current Progress
- Django project and DRF installed
- `tasks` app created
- Basic folder structure in place
- GitHub repository initialized
- `.gitignore` added for Python/Django
- Ready for models, serializers, and API endpoints

---

## Project Structure
task_management_api/
│
├── tasks/ ← Task app (models, serializers, views)
├── task_management_api/ ← Django project settings
├── manage.py ← Django management file
├── venv/ ← Virtual environment (ignored)
└── .gitignore

License

This project is open source and available under the MIT License
.

Contact

Developer: Rebi Edward Akpa
Email: rebifaizahedwardakpa@gmail.com