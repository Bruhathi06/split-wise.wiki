
##   Sprint 1: User Stories and Implementation
###  User Story 1: Error Handling for Login Credentials

#### As a user, I want to see an error message if my login credentials are incorrect so that I can try again.

### Acceptance Criteria
1. Implement error handling for incorrect login details.
2. Display an error message for incorrect credentials.

### Implementation Steps
#### 1. Error Handling Logic:

* In the login() function of app.py, check if the entered email and password match any user in the database.
* If there is no match, flash an error message indicating invalid credentials.

* app.py
```python

if user:
    session['username'] = user[0]
    return redirect(url_for('welcome'))
else:
    flash("Invalid email or password")
    redirect(url_for('login'))
```


#### 2.Display Error Message:

* Use Flask's flash() function to show an error message on the login page when the credentials are invalid.
#### Code Changes
* login.html :
```html
{% with messages = get_flashed_messages() %}
    {% if messages %}
        <ul>
        {% for message in messages %}
            <li>{{ message }}</li>
        {% endfor %}
        </ul>
    {% endif %}
{% endwith %}
```

## User Story 2: Password Reset Functionality

#### As a user, I want to reset my password if I forget it so that I can regain access to my account.

### Acceptance Criteria
* 1.Write backend code to generate and store a secure reset token with an expiration time.
* 2.Implement functionality to send the reset link via email to the user's registered address.
* 3.Build the frontend where users input a new password after following the link.
* 4.Write logic to validate the token and check its expiration before resetting the password.
* 5.Implement backend logic to update the password securely and invalidate the token.

### Implementation Steps

#### 1. Generate Reset Token:

#### Create a function GenerateResetLink() in services.py that generates a secure token and stores it with an expiration time.

```python
def GenerateResetLink(email, reset_tokens):
    token = secrets.token_urlsafe()
    expiration = datetime.utcnow() + timedelta(minutes=5)
    reset_tokens[token] = (email, expiration)
    return f"http://{hostIp}:8097/reset_password/{token}?email={email}"
```


#### 2. Send Reset Link via Email:

*  Call the send_reset_email() function in the forgot_password() route after checking if the user exists.

```python
if CheckUser(email):
    reset_link = GenerateResetLink(email, reset_tokens)
    send_reset_email(email, reset_link)
    return "A password reset link has been sent to your email."
```

#### 3. Frontend for New Password Input:

Create resetpassword.html for users to enter their new password after clicking the reset link.

```html
<form action="{{url_for('newPassword')}}" method="POST">
    <input type="email" value="{{email}}" name="email" placeholder="Enter email" >
    <input type="text" autocomplete="off" name="password" placeholder="Enter new password">
    <input type="submit" value="Change Password">
</form>
```

#### 4. Token Validation Logic:
* In the reset_password() route, check if the token is valid and has not expired before allowing the password reset.

```python
if datetime.utcnow() > expiration:
    flash('The reset link has expired. Please request a new one.', 'danger')
    return redirect(url_for('forgot_password'))
```

#### 5. Update Password:
* In the newPassword() route, update the user's password in the database.
```database
query = f'''UPDATE users SET password ='{password}' WHERE email= '{email}' '''
```

### Code Modifications:
* forgot_password.html:
##### A simple form to enter the email for password reset.
* resetpassword.html:
```html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Enter Email</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.0.0/dist/css/bootstrap.min.css" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">
</head>
<body>
    <form action="{{url_for('newPassword')}}" method="POST">
        <input type="email" value="{{email}}" name="email" placeholder="Enter email">
        <input type="text" autocomplete="off" name="password" placeholder="Enter new password">
        <input type="submit" value="Change Password">
    </form>
</body>
</html>
```

### Database Interaction
#### The user's new password will be updated in splitwise.db once they submit their new password through the form.


### Additional Code Implementations:
### Database Setup:
* The database contains a users table with fields for email, password, name, and phone.

```python
def init_db():
    conn = sqlite3.connect(db_path)
    cursor = conn.cursor()

    # Create users table with email, password, name, and phone number
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            email TEXT NOT NULL UNIQUE,
            password TEXT NOT NULL,
            name TEXT NOT NULL,
            phone TEXT NOT NULL
        )
    ''')
    conn.commit()
    conn.close()
```



### Routes:
#### 1. Login Route:
* Handles user login and session management.

#### 2. Forgot Password Route:
* Generates and sends password reset links via email.

#### 3.Reset Password Route:
* Validates reset token and allows users to update their password.

#### 4.New Password Route:
* Updates the user’s password in the database after validation.
