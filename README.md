# Student Registration & Login System

A Flask-based web application for student registration and authentication with profile management.

## Features

- **User Registration**: Students can register with their personal information
  - Name, Age, Phone Number
  - Education Level
  - Email and Password
- **User Login**: Secure authentication using email and password
- **Profile Display**: View registered student information after successful login
- **Duplicate Prevention**: Email validation to prevent duplicate registrations
- **JSON Storage**: Lightweight data persistence using JSON files

## Technologies Used

- **Backend**: Flask (Python Web Framework)
- **Frontend**: HTML, CSS
- **Storage**: JSON file-based database
- **Language**: Python 3.x

## Installation

1. **Clone the repository**:
   ```bash
   git clone <your-repository-url>
   cd student_app
   ```

2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv .venv
   .venv\Scripts\activate  # On Windows
   source .venv/bin/activate  # On macOS/Linux
   ```

3. **Install dependencies**:
   ```bash
   pip install flask
   ```

## Usage

1. **Run the application**:
   ```bash
   python app.py
   ```

2. **Access the application**:
   - Open your browser and navigate to `http://localhost:5000`
   - You'll be directed to the login page

3. **Register a new account**:
   - Click on the registration link/button
   - Fill in your details
   - Submit to create your account

4. **Login**:
   - Use your registered email and password
   - View your profile information after successful login

## Project Structure

```
student_app/
│
├── app.py                  # Main Flask application with routes
├── db.py                   # Database class for user operations
├── users.json              # User data storage (auto-generated)
├── requirements.txt        # Python dependencies (if created)
├── .gitignore             # Git ignore file
│
├── templates/             # HTML templates
│   ├── login.html         # Login page
│   ├── register.html      # Registration page
│   ├── perform_login.html # User profile display
│   └── perform_registration.html
│
└── static/                # Static files
    └── style.css          # CSS styling

```

## Routes

- `/` - Login page (GET)
- `/register` - Registration page (GET)
- `/perform_registration` - Handle registration (POST)
- `/perform_login` - Handle login authentication (POST)

## Important Notes

⚠️ **Security Warning**: This is a basic educational project. For production use:
- Implement password hashing (use `werkzeug.security` or `bcrypt`)
- Add CSRF protection
- Use a proper database (PostgreSQL, MySQL, SQLite)
- Implement session management
- Add input validation and sanitization
- Use HTTPS in production

## Future Enhancements

- [ ] Password hashing for security
- [ ] Session management
- [ ] Logout functionality
- [ ] Password reset feature
- [ ] User profile editing
- [ ] Admin dashboard
- [ ] Search and filter students
- [ ] Export data to CSV/Excel

## Contributing

Feel free to fork this project and submit pull requests for improvements!

## License

This project is open source and available for educational purposes.
