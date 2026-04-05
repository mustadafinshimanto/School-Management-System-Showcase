# School Management System

**Developer**: Mustadafin Shimanto  
**Project Status**: Showcase Only

> [!IMPORTANT]
> **Showcase & Copyright Notice**
> 
> This repository is maintained strictly as a **showcase** of my development capabilities and the effectiveness of **AI-driven Live Coding** (using the **Antigravity** IDE).
> 
> Please be advised that:
> - **Exclusive Copyright**: All rights, including the entire codebase and its architecture, are reserved exclusively by the developer, **Mustadafin Shimanto**.
> - **Commercial Project**: This system is currently **sold locally** as a proprietary solution for educational institutions.
> - **Usage Restrictions**: Public or private redistribution, direct use, or unauthorized modification of this code is **prohibited**. This repository is not intended to be a public library or a toolkit for others to use.
> 
> If you are interested in a similar solution or the proprietary version of this software, please contact the developer directly.

---

A comprehensive, Django-based School Management System (SMS) designed to streamline academic and administrative operations. 
This system provides a robust platform for managing students, teachers, parents, academic sessions, attendance, fees, exams, and more.

## 🚀 Features

- **User Management**: Custom user roles for Admin, Teachers, Students, and Parents.
- **Academic Management**:
  - Manage Academic Sessions, Divisions, Classes, and Sections.
  - Subject assignments and Class Routines (Schedules).
  - Syllabus management and distribution.
- **Attendance System**: Track daily student attendance by subject and class.
- **Fee Management**:
  - Define fee categories and structures.
  - Record and track student fee payments.
- **Academic Tools**:
  - Assignments and Submissions (with grading).
  - School Notices and Announcements with role-based targeting.
  - Question bank and Exam management (in progress/integrated).
- **Dashboard**: Role-specific dashboards for at-a-glance information.

## 🛠️ Tech Stack

- **Backend**: Django 5.2+
- **Database**: SQLite (Development) / PostgreSQL (Recommended for Production)
- **Frontend**: Django Templates, Vanilla CSS, JavaScript
- **Dependencies**: `django-widget-tweaks`, `pillow`, `pandas`, `openpyxl`, `reportlab`

## 📋 Prerequisites

- Python 3.10+
- pip (Python package manager)

## ⚙️ Setup for Local Review (For Developers)

*The follow steps are for the purpose of demonstrating the implementation steps and are not an invitation for general use.*

1. **Clone the repository**:
   ```bash
   git clone https://github.com/mustadafinshimanto/School-Management-System-Showcase.git
   cd School-Management-System-Showcase
   ```

2. **Create a virtual environment**:
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Environment Variables**:
   Copy the template file and update your secrets:
   ```bash
   cp .env.example .env
   ```
   *Edit `.env` and set your `SECRET_KEY` and `DEBUG` status.*

5. **Run Migrations**:
   ```bash
   python manage.py migrate
   ```

6. **Create a Superuser**:
   ```bash
   python manage.py createsuperuser
   ```

7. **Run the development server**:
   ```bash
   python manage.py runserver
   ```

## 📄 License & Intellectual Property

This project is **Proprietary Software**. 
- **Copyright (c) 2024-2025 Mustadafin Shimanto**.
- All rights reserved.
- No permission is granted for reuse, redistribution, or modification by third parties.

---
*Built with professional craftsmanship and AI excellence.*

