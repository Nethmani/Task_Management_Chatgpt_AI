# Full-stack Task Management System

A modern, responsive task management application built with Python Flask and SQLite. This application allows users to sign up, log in, and manage their personal task lists with a clean and interactive user interface.

## Features

*   **User Authentication**: Secure Signup and Login functionality using JWT (JSON Web Tokens) with HttpOnly cookies for enhanced security.
*   **Task Management**: Full CRUD (Create, Read, Update, Delete) operations for tasks.
*   **User Isolation**: Users can only access and manage their own tasks.
*   **Modern UI/UX**:
    *   Responsive design using Bootstrap 5.
    *   "Glassmorphism" styling for a sleek, modern look.
    *   Smooth animations and transition effects.
    *   Interactive toast notifications for user feedback.
    *   Loading spinners for asynchronous operations.
*   **API-Driven**: Backend `auth` and `tasks` logic exposed via RESTful API endpoints.

## Tech Stack

*   **Backend**: Python, Flask, Flask-SQLAlchemy, Flask-JWT-Extended
*   **Database**: SQLite
*   **Frontend**: HTML5, CSS3, JavaScript (ES6+), Bootstrap 5
*   **Security**: Password hashing (Werkzeug), CSRF protection (via JWT cookies)

## Prerequisites

*   Python 3.8 or higher
*   pip (Python package installer)

## Installation

1.  **Clone the repository** (if applicable) or download the source code.

2.  **Navigate to the project directory**:
    ```bash
    cd gemini
    ```

3.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configuration**:
    The application uses a `config.py` file with default settings. You can modify environment variables or the config file directly if needed (e.g., `SECRET_KEY`, `SQLALCHEMY_DATABASE_URI`).

## Usage

1.  **Run the application**:
    ```bash
    python app.py
    ```

2.  **Access the application**:
    Open your web browser and navigate to: [http://127.0.0.1:5000/](http://127.0.0.1:5000/)

3.  **Get Started**:
    *   Click on "Signup" to create a new account.
    *   Log in with your credentials.
    *   Start adding, editing, and completing tasks on your dashboard.

## API Endpoints

### Authentication (`/auth`)
*   `POST /auth/signup`: Create a new user account.
    *   Body: `username`, `password`
*   `POST /auth/login`: Authenticate a user and receive a JWT cookie.
    *   Body: `username`, `password`

### Tasks (`/tasks`)
*   `GET /tasks/`: Retrieve all tasks for the logged-in user.
*   `POST /tasks/`: Create a new task.
    *   Body: `title`, `description`, `status`
*   `PUT /tasks/<task_id>`: Update an existing task.
    *   Body: `title`, `description`, `status`
*   `DELETE /tasks/<task_id>`: Delete a task.

## File Structure

```
gemini/
├── app.py              # Application entry point
├── config.py           # Configuration settings
├── requirements.txt    # Python dependencies
├── instance/           # Instance folder (contains sqlite db)
├── models/             # Database models
│   ├── __init__.py
│   ├── user.py         # User model
│   └── task.py         # Task model
├── routes/             # Route definitions
│   ├── __init__.py
│   ├── auth.py         # Authentication routes
│   ├── tasks.py        # Task CRUD routes
│   └── views.py        # Frontend view routes
├── static/             # Static assets
│   └── css/
│       └── style.css   # Custom styles
└── templates/          # HTML templates
    ├── base.html       # Base template with common layout
    ├── login.html      # Login page
    ├── signup.html     # Signup page
    └── dashboard.html  # Main dashboard
```
