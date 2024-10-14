
## Overview

The Splitwise clone application is designed to allow users to split expenses, manage their accounts, and handle basic user authentication. This documentation outlines the key features, including user registration, login, and password reset functionalities. The backend logic uses Flask for web handling and SQLite for database management.

## Key Features
### 1. User Authentication
* Users can sign up and log in using their email and password.
* Passwords are securely stored in the SQLite database
### 2. Password Reset
* Users can request a password reset if they forget their password.
* A reset link is sent via email, and users can create a new password using that link.
### 3. User Profile Management
* **Update Name:** Allows users to modify their displayed name.
* **Upload/Change Profile Picture:** Users can upload or update their profile photo.
* **Generate QR Code:** A QR code is generated for easy access to the user's profile.


## Implementation Highlights
### 1. User Registration
* Users fill out a registration form that collects their email, password, name, and phone number.
* Upon submission, the user’s details are securely stored in the SQLite database.


```python
# Register user in database
cursor.execute('INSERT INTO users (email, password, name, phone) VALUES (?, ?, ?, ?)', (email, password, name, phone))
```

### 2. Login with Error Handling
* Users provide their email and password to log in.
* If credentials are incorrect, an error message is displayed, , allowing them to try again.


``` python
if not user:
    flash("Invalid email or password", "danger")
```


### 3. Password Reset Functionality
* A secure token is generated when users request a password reset, and it is sent via email with an expiration time.
* The user can follow the reset link to enter a new password, which will be updated in the database after validation.

```python
expiration = datetime.utcnow() + timedelta(minutes=5)
reset_tokens[token] = (email, expiration)
```

### 4.User Profile
* Users can view and edit their profile, including updating their name and profile picture.
* A QR code feature helps users share or access their profile easily.


## Database Structure
The SQLite database contains a `users` table with the following fields:
- **email**
- **password**
- **name**
- **phone number**



## Routes Overview
1. **Login Route**: Handles user login and manages sessions.
2. **Registration Route**: Allows new users to sign up and stores their details in the database.
3.** Forgot Password Route**: Sends an email with a reset link to users who have forgotten their password.
4. **Password Reset Route**: Allows users to securely update their password after validating the reset token.


