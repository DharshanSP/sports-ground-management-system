# Sports Ground Management System

A comprehensive Django-based system for managing sports grounds, booking slots, and handling payments.

## Features

- **Ground Management**: Add, edit, view, and delete sports grounds
- **Slot Management**: Create and manage time slots for each ground
- **User Registration and Authentication**: Secure user login and registration
- **Booking System**: Book available slots for specific grounds
- **Payment Processing**: Process payments for bookings
- **Admin Dashboard**: Comprehensive dashboard for administrators
- **User Dashboard**: User-friendly dashboard for registered users
- **Reports**: Revenue and occupancy reports for administrators

## Tech Stack

- **Backend**: Django (Python)
- **Database**: PostgreSQL (production) / SQLite (development)
- **Frontend**: HTML, CSS, Bootstrap 5
- **Form Handling**: Django Forms, Crispy Forms
- **Authentication**: Django's built‑in authentication system
- **Version Control**: Git
- **Environment Management**: Python virtual environments (`venv`)

## Installation and Setup

1. Clone the repository
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   .\venv\Scripts\activate   # Windows
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Set up the database:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```
5. Create a superuser:
   ```bash
   python manage.py createsuperuser
   ```
6. Run the development server:
   ```bash
   python manage.py runserver
   ```

## Project Structure

- `ground_management/`: Main app containing models, views, and forms
- `sports_ground_management/`: Project settings and URL configuration
- `templates/`: HTML templates for the web interface
- `static/`: Static files (CSS, JavaScript, images)
- `media/`: User‑uploaded files (ground images)

## Functionalities Overview

- **Ground Management**: Administrators can add new sports grounds with details such as name, location, and sport type.
- **Slot Scheduling**: Define available time slots for each ground, preventing double‑booking.
- **User Accounts**: Users can register, log in, and manage their profile.
- **Booking Workflow**: Users browse grounds, select slots, and confirm bookings.
- **Payment Integration**: Securely handle payments for confirmed bookings.
- **Reporting**: Generate revenue and occupancy reports for administrative insight.

## License

This project is created for educational purposes for a DBMS subject.