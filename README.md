# Employee Payroll Management System

A Python payroll project with a console application and a Flask web portal. It demonstrates employee record management, payroll calculations, authentication, role-based access, approval workflows, and storage integration.

> **Privacy note:** This repository is public. Do not add real employee names, IDs, passwords, payroll records, database files, or secret configuration. Use fictional test data only.

## Main capabilities

- Employee record management
- Payroll calculation and reporting
- Login and password management
- Role-based access control
- Approval workflow for selected employee changes
- Local JSON and PostgreSQL storage options
- Audit logging and automated tests

## Technology

- Python
- Flask
- SQLite / JSON / PostgreSQL (depending on configuration)
- HTML, CSS, and JavaScript
- pytest

## Run locally

1. Clone this repository.
2. Create and activate a Python virtual environment.
3. Install the dependencies listed in `requirements.txt`.
4. Configure environment variables using a local `.env` file. Never commit this file.
5. Review the sample-data and database configuration before running the application.
6. Start the console application with:

```bash
python main.py
```

Follow the project-specific instructions in the source files to start the web portal.

## Security and limitations

This is an educational project, not a production-ready payroll platform. Before any real-world use, it would need a professional security review, stronger operational controls, secure deployment configuration, backups, privacy safeguards, and compliance review.

## Learning goals

This project is part of my practical Python learning journey. It helps me practice object-oriented programming, application structure, file and database handling, authentication, access control, testing, and backend development.
