
## Overview

The Splitwise clone application is designed to allow users to split expenses, manage their accounts, and handle basic user authentication. This documentation outlines the key features, including user registration, login, password reset functionalities, and profile management. The backend logic uses Flask for web handling and SQLite for database management.

## Key Features
### Sign In / Sign Up Page
**1. User Authentication:** 
* Users can sign up and log in using their email and password.
* Passwords are securely stored in the SQLite database.

**2. Password Reset:**
* Users can request a password reset if they forget their password.
* A reset link is sent via email, allowing users to create a new password using that link.

### Home Page
**1. User Profile Management:**
* Update Name: Allows users to modify their displayed name.
* Upload/Change Profile Picture: Users can upload or update their profile photo.
* Generate QR Code: A QR code is generated for easy access to the user's profile.

**2. Friends Management:**
* Add, update, and view friends with details like name, phone, and email.
* Prevents duplicate entries by ensuring unique friend names.

**3. Groups Management:**
* Create and manage groups and add friends to groups.
* View all groups and their members.

**4. Account and Activity Pages:**
* Placeholder routes for viewing account details and tracking recent activities.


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

### 4. User Profile
* Users can view and edit their profile, including updating their name and profile picture.
* A QR code feature helps users share or access their profile easily.

## 5. Friends Management:

### Overview of Friends Management
The Friends Management section enables users to manage their contacts within the Splitwise Clone app. Users can add friends, keep track of shared expenses, and view transaction histories, making it easier to manage expenses and settle dues.

### Friends Management Functionalities
**1. Adding Friends and Viewing Friends List**
* Users can add friends from the existing contact list in the app, displayed in a streamlined list format for easy selection.
* Upon adding, friends appear in the user’s list, available for expense tracking.

**2. Adding an Expense and Splitting the Bill Between Two Friends**
* Users can select two friends to split a bill, specifying the total expense amount.
* The expense will automatically calculate each friend’s share, storing the details in the database for transparency and easy tracking.

**3. Expense and History Tracking**
* Users can add expenses linked to specific friends, which splits the total amount between the users involved.
* The History page displays a breakdown of expenses, showing who paid, the total amount, and any amounts owed.

### Route Details
**1. /friendsOptions/<username>**
* This route displays the options under Friends Management, like adding a friend or viewing the friends list, based on the current user’s ID (curId).

**2. /addFriend/<username>**
* Adds a friend to the user’s friend list. It checks the database to ensure no duplicate entries and displays the list of available users who can be added.

**3. /addExpense**
* Allows users to enter expense details, select two friends, and record the shared amount. Updates the database with the expense details.

**4. /history**
* Displays the transaction history for the current user, summarizing shared expenses and amounts owed or due.

### UI Pages Overview
1. friends.html
* Displays friend options and manages friend-related tasks, such as adding new friends or viewing existing contacts.

2. friendslist.html
* Shows a detailed list of friends for easy access to individual contact details and expense records.

3. expense.html
* Provides an interface for users to enter expense details, select two friends, and specify the shared expense values.

4. history.html
* Shows the history of expenses, with details on the total amount, who paid, and balances owed, offering transparency in transactions.

### 6. Groups Management:

* Users can create and manage groups and add friends to them, along with viewing all group members.

## Database Structure
The SQLite database contains the following tables:

1.  **Users**
- **email** (TEXT, Primary Key)
- **password** (TEXT)
- **name** (TEXT)
- **phone** (TEXT)

2.  **Friends**
- **id** (INTEGER, Primary Key, Auto-Increment)
- **name** (TEXT, Not Null, Unique)
- **phone** (TEXT)
- **email** (TEXT)

3.  **Groups**
- **id** (INTEGER, Primary Key, Auto-Increment)
- **name** (TEXT, Not Null)

4.  **Group Members**
- **group_name** (TEXT, Foreign Key referencing groups)
- **member_name** (TEXT, Foreign Key referencing friends)
- **Composite Primary Key**: (group_name, member_name)


## Routes Overview
1. **Login Route**: Handles user login and manages sessions.

2. **Registration Route**: Allows new users to sign up and stores their details in the database.

3. **Forgot Password Route**: Sends an email with a reset link to users who have forgotten their password.

4. **Password Reset Route**: Allows users to securely update their password after validating the reset token.

5. **Profile Management Route**: Users can view and edit their profiles, including options to update their name and profile picture and generate a QR code.
6. **Friends Management Route**:
* /friends: Displays all friends.
* /add_friend [POST]: Adds or updates a friend's information (name, phone, email).
7. **Groups Management Route**:
* /groups: Displays all groups and their members.
* /add_to_group [POST]: Adds a friend to a group.
8. **Account and Activity Route**:
* /account: Displays account details (placeholder).
* /activity: Displays recent activities (placeholder).
9. **Add Page (/add)**:
* Displays the form for adding friends or groups.
