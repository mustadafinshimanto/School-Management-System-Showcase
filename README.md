# School Management System

**Developer**: Mustadafin Shimanto  
**Project Status**: Showcase Only (Legacy / Previous Version)

---

<img src="school_banner.png" alt="School Banner" width="400" />

---

> [!IMPORTANT]
> **Showcase & Copyright Notice**
> 
> This repository is maintained strictly as a **showcase** of my development capabilities and the effectiveness of **AI-driven Live Coding** (using the **Antigravity** IDE).
> 
> Please be advised of the following critical terms:
> - **Live in Production**: This project is **currently sold and live in production** as a proprietary solution for various educational institutions.
> - **Old Version Showcase Only**: The source code available in this repository is purely a **showcase of a previous, legacy version** of the project. 
> - **Latest Code Restricted**: The developer is strictly **unable to share the latest code** or current production updates of this project due to direct client requests and non-disclosure agreements.
> - **Exclusive Copyright**: Full copyright of this project and the entire codebase resides exclusively with the developer, **Mustadafin Shimanto**.
> - **Usage Restriction**: This codebase is not permissible to be used anywhere in production, public, or private commercial/non-commercial environments. Redistribution, direct use, or unauthorized modification of this code is **strictly prohibited**.
> 
> If you are interested in a similar custom solution or the proprietary production version of this software, please contact the developer directly.

---

## 🚀 Overview

A comprehensive, full-stack School Management System (SMS) built with Python/Django and SQLite designed to streamline academic and administrative operations. This system provides a secure, robust, and highly scalable platform for managing students, teachers, parents, academic sessions, attendance, fees, exams, and communication boards.

---

## 🏗️ System Architecture & Workflow

To visualize the interactions between stakeholders and the system's infrastructure, here is the high-level application architecture and information flow:

```mermaid
graph TD
    %% Roles
    Admin[Admin Users] -->|Full System Controls| DjangoApp
    Teacher[Teachers] -->|Grades, Attendance, Assignments| DjangoApp
    Student[Students] -->|Submissions, Timetables, Notices| DjangoApp
    Parent[Parents] -->|Performance, Fees, Attendance| DjangoApp

    %% Backend System
    subgraph Django Core Application
        DjangoApp[Django Backend Framework 5.2+]
        DjangoApp --> Middleware[Authentication & RBAC Middleware]
        Middleware --> Router[URL Routers & Dispatcher]
        Router --> Views[Class-Based / Functional Views]
        Views --> Forms[Django Forms / Widget Tweaks]
    end

    %% Storage & Database
    Views --> DB[(SQLite / PostgreSQL DB)]
    Views --> FileStorage[File System Storage]
    FileStorage -->|Report Generation| Reports[PDFs / Excel Reports]
    FileStorage -->|Student Assets| Media[Syllabus, Submissions, Media]

    classDef role fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef core fill:#ede7f6,stroke:#4527a0,stroke-width:2px;
    classDef store fill:#efebe9,stroke:#3e2723,stroke-width:2px;
    
    class Admin,Teacher,Student,Parent role;
    class DjangoApp,Middleware,Router,Views,Forms core;
    class DB,FileStorage,Reports,Media store;
```

### 🔐 User Flow Sequence: Homework Submission & Grading Example

```mermaid
sequenceDiagram
    autonumber
    actor Teacher as Teacher
    actor Student as Student
    participant SMS as SMS Django Backend
    participant DB as SQLite Database

    Teacher->>SMS: Creates Homework / Assignment
    SMS->>DB: Stores Assignment Data & Metadata
    Student->>SMS: Accesses Assignment via Student Portal
    Student->>SMS: Submits Completed Assignment (File Upload)
    SMS->>DB: Saves Student's Submission
    Teacher->>SMS: Reviews & Grades Submission
    SMS->>DB: Updates Grades & Feedback
    SMS->>Student: Notifies Student / Displays Grades on Dashboard
```

---

## 🛠️ Comprehensive Features Breakdown

The School Management System includes several major modules, each designed with unique business logic:

### 1. Advanced User Management (RBAC)
- **Multi-Tenant / Multi-Role Authentication**: Custom extended Django `AbstractUser` mapping Admins, Teachers, Students, and Parents.
- **Dynamic Profiles**: Extensive user data models storing individual demographics, registration identifiers, and relevant history.
- **Access Level Guards**: Strict permission mixins preventing unauthorized users from tampering with data outside their assigned classes or sections.

### 2. Academic Lifecycle Management
- **Hierarchical Structuring**: Models support dynamic configuration of Academic Sessions, Divisions, Classes, Sections, and Courses.
- **Class Schedules (Routines)**: Visual and tabular representations of daily or weekly teaching schedules.
- **Syllabus & Coursework Management**: File handling for distribution of syllabuses and educational resources across specific student categories.

### 3. Smart Attendance tracking
- **Subject & Period-Level Attendance**: Fine-grained attendance capturing systems.
- **Instant Status Indicators**: Toggle features for Present, Absent, and Late.
- **Attendance History & Analytics**: Generates analytical reports to detect trends in student absenteeism.

### 4. Comprehensive Fee Management
- **Customizable Fee Structures**: Dynamic creation of fee heads (e.g., Tuition Fee, Sports Fee, Exam Fee).
- **Payment Lifecycle tracking**: Tracks individual pending balances, complete payments, and partial payments.
- **Receipt Printing**: Integrated reporting engine supporting invoice printing.

### 5. Examination, Assignments & Results Portal
- **Online Homework & Assignments**: Upload prompts and track submissions per class and per subject.
- **Exam Management & Grading System**: Input exam schedules and assign grades against performance.
- **Question Bank Integration**: Storage system for past examination questions categorized by difficulty and subject.

---

## ⚙️ Technical Stack Deep-Dive

### Backend Technologies
- **Python 3.10+ & Django 5.2+**: Leveraging Django's Model-View-Template (MVT) pattern, Class-Based Views (CBVs), and robust built-in admin panel.
- **SQLite Database**: Used for local review and showcase development with highly normalized relationships. Supports direct replacement with **PostgreSQL** for enterprise deployment.
- **Django Middleware**: Custom security and access control middleware to evaluate session privileges dynamically.

### Frontend Technologies
- **Vanilla CSS & Flexbox/Grid**: Premium visual styling without external component framework overhead. Offers extreme flexibility, smooth performance, and complete design control.
- **Django Templates**: Dynamic backend-rendered HTML utilizing contextual template tags and custom filters.
- **Vanilla JavaScript**: Asynchronous interactions (AJAX fetches) for instant data submittals without refreshing entire pages.

### Core System Utilities
- `django-widget-tweaks`: Used to inject specific frontend CSS classes directly into Django form fields without altering Python source code.
- `pillow`: For dynamic image processing (e.g., student and staff photo scaling and asset validation).
- `pandas` & `openpyxl`: Backend pipelines parsing incoming CSV/Excel files for bulk uploads of student records or marks.
- `reportlab`: For rendering highly detailed, pixel-perfect PDFs such as grade sheets and payment receipts.

---

## 📋 Installation & Local Review

*The following steps are strictly provided to demonstrate code compilation and functionality, and do not constitute an authorization for any other usage.*

1. **Clone the showcase repository**:
   ```bash
   git clone https://github.com/mustadafinshimanto/School-Management-System-Showcase.git
   cd School-Management-System-Showcase
   ```

2. **Create and activate a virtual environment**:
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

4. **Initialize environment variables**:
   Create a `.env` file based on `.env.example`:
   ```bash
   cp .env.example .env
   ```
   *Edit `.env` and fill out your `SECRET_KEY` and `DEBUG` configurations.*

5. **Run database migrations**:
   ```bash
   python manage.py migrate
   ```

6. **Create a Superuser**:
   ```bash
   python manage.py createsuperuser
   ```

7. **Start the development server**:
   ```bash
   python manage.py runserver
   ```

---

## 📄 License & Intellectual Property

This software is **Proprietary**. 
- **Copyright (c) 2024-2026 Mustadafin Shimanto**.
- All rights reserved.
- No permission is granted for reuse, redistribution, modification, or any production deployment.

---
*Built with professional craftsmanship and AI excellence using the Antigravity IDE.*
