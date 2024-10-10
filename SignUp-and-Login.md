**Splitwise**

* This documentation provides an overview of the Splitwise clone application, including the main application logic and the user interface components. The application allows users to register and log in.
* The app.py file contains the backend logic for the Splitwise clone application, utilizing Flask and SQLite to manage user authentication and session management.

**Features**

* Session Management: Users can log in and maintain their session.
* Database Management: Users' information is stored in an SQLite database.
* Dynamic Routing: Routes for home, registration, login, and welcome pages are defined.

**Home Page Template (home.html)**

The home.html file is the landing page for the application, presenting options for users to sign up or log in.

**Features**

Navigation Buttons: Allows users to navigate to the registration and login pages.

**Registration Page Template (register.html)**

The register.html file facilitates new user registration, allowing them to enter necessary details.

**Features**

* Registration Form: Collects user email, password, name, and phone number.
* Database Storage: User details are stored in the SQLite database upon registration.

**Login Page Template (login.html)**

The login.html file allows users to log into their accounts, providing fields for email and password.

**Features**

Simple Login Form: Allows users to input their login credentials.