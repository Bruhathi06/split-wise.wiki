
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
The Friends Management section in the Splitwise Clone app enables users to manage their contacts, track shared expenses, and view detailed transaction histories, simplifying the process of managing expenses with friends.

### Friends Management Functionalities
**1. Adding Friends and Viewing Friends List**
* Users can add friends from the existing contact list, which appears in a streamlined format for easy selection and expense tracking.

**2. Adding an Expense and Splitting the Bill Between Two People**
* As a user, you can select one friend to split a bill with, making it a two-person expense. You can either log in to record the expense you paid with your friend or have your friend log in to record an expense they covered with you. This setup ensures that each expense is tracked accurately between two 
people and is recorded in the database for transparency and easy reference.


**3. Expense and History Tracking**
* The History page provides a breakdown of expenses linked to each friend, displaying details such as who paid, the total amount, and any amounts owed. Users can easily track and settle dues with each friend.

**4. Detailed Transaction Tracking**
Each transaction includes fields like:
* Payer: The person who initially paid the expense.
* Recipient: The friend who owes a share of the expense.
* Transaction Date: The date the expense was recorded for chronological tracking.
* Category: Type of expense (e.g., groceries, rent) for added context.
* Amount: Total transaction amount, showing each user's share.
These details provide users with a comprehensive view of expenses, supporting more organized tracking and management.

**5.Enhanced History View and Analytics**
* Layout: The History page layout displays each transaction in a clear, structured format with labels for the payer, recipient, date, category, and amount, allowing users to quickly review recent expenses and identify pending dues.
* Monthly Expenses Breakdown: The Friends Management section now includes an Analytics option that provides a monthly breakdown of expenses by category. A stacked bar chart visualizes expenses, helping users understand spending patterns and manage finances more effectively.
* Accessibility: This chart is accessible through the analytics option under the Friends section, allowing users to easily monitor their monthly expenses across different categories.

**Backend Logic**
* **Database Modifications:** Added a new transaction_date field to the friends_expenses table to store the date of each transaction. This supports accurate date-based tracking of expenses.
* **Expense Calculation:** Implemented backend functions to split expenses equally among friends and store each participant’s share along with other transaction details.
* **Data Retrieval:** Optimized queries to retrieve comprehensive transaction data, including payer, recipient, date, category, and amount, for accurate display on the History page.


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
**1. friends.html**
* Displays friend options and manages friend-related tasks, such as adding new friends or viewing existing contacts.

**2. friendslist.html**
* Shows a detailed list of friends for easy access to individual contact details and expense records.

**3. expense.html**
* Provides an interface for users to enter expense details, select two friends, and specify the shared expense values.

**4. history.html**
* Shows the history of expenses, with details on the total amount, who paid, and balances owed, offering transparency in transactions.

**5.analytics.html**
* The analytics.html page displays a stacked bar chart that provides a monthly breakdown of expenses categorized by type. Each bar chart represents the total expenses for a specific date, with color-coded segments indicating different categories, such as utilities rent and groceries. This visual representation helps users understand spending patterns over time, enabling them to manage their budget more effectively. The chart also includes tool tips displaying the exact amount for each category, making it easier to interpret specific expenses at a glance.

### 6. Groups Management:

## Overview of Groups Management:

The Groups feature in this application allows users to create, view, and manage groups for splitting expenses. Below is an overview of how each part of the groups feature is implemented, including the relevant routes and their functionality.

**Database Structure**
The following tables are used to store group-related information:

**groups_table:** Stores the group names.

**group_name:** The unique name of the group (Primary Key).
**members: **Stores information about the members of each group.

**id:** The unique ID of the member (Primary Key).
**group_name:** The name of the group the member belongs to (Foreign Key referencing groups_table).
**name:** The name of the group member.
**phone:** The phone number of the group member.
**email:** The email address of the group member.
**expenses: **Stores information about expenses split among group members.

**id:** The unique ID of the expense (Primary Key).
**group_name:** The name of the group for the expense (Foreign Key referencing groups_table).
**category: **The category of the expense.
**total_amount:** The total amount of the expense.
**split_amounts:** A JSON string representing how the total amount is split among the group members.

### Routes and Functionalities
**1. /groups (Groups Overview)**

* Purpose: Display the main groups page, which provides options to create groups, view existing groups, and split expenses.
Template: groups.html
* Access: Only accessible if the user is logged in.
**2. /create_group (Create Group)**

* Method: GET and POST
* Purpose: Allows the user to create a new group by providing a unique group name and member details.
* Template: create_group.html
* **Functionality**:
On a POST request, the group name, member names, phone numbers, and email addresses are collected.
The group information is stored in the groups_table, and each member's information is stored in the members table.
If the group name already exists, an error message is displayed.
**3. /view_groups (View Groups)**

* Method: GET
* Purpose: Displays all the existing groups along with the members in each group.
* Template: view_groups.html
* **Functionality**:
Fetches all groups from the groups_table and for each group, fetches its members from the members table.
Displays the group name and the list of its members (name, phone, email).
**4. /split_expense (Split Expense)**

* Method: GET and POST
* Purpose: Allows users to split an expense among group members.
* Template: split_expense.html and split_result.html
* **Functionality**:
On a GET request, displays a list of groups for the user to select from.
On a POST request, the user selects a group, specifies the expense category, and the total amount.
The total amount is split equally among the members of the group.
The split information is saved in the expenses table, and the split result is displayed to the user.
**Error Handling**
1. Duplicate Group Names: If a user attempts to create a group with a name that already exists, they receive an error message to choose a different group name.
2. Empty Group: When attempting to split an expense, if no members are found for the selected group, an error message is displayed asking the user to add members before proceeding.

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

## **Design of  User Profile and Contact Us System**

This web application manages a user profile and includes a following options delineated below:

1. Feature to update the Name
2. Option to upload/change the profile picture
3. Contact_Us form to escalate the query of the user

This web application allows users to manage their profile and contact the system administrator through a simple form. Built using Flask, it interacts with CSS and HTML for styling and creation of front-end. 

### **Technologies Used**

A quick overview of the technologies and tools involved in building the project:
1. **Flask:** A lightweight Python web framework.
1. **HTML:** Used for creating the front-end user interface (templates).
1. **CSS:** Used for styling the front-end.
1. **Visual Studio:** for Running and Testing.

### **Purpose**
This section explains how to use the application, guiding users through basic functionalities:
Viewing the Profile: The home route displays the user’s profile.
Updating the Profile: You can update the user's name using a simple form.
Submitting a Contact Message: The route allows users to submit a contact form with their name, email, and message.

# User Activity Feature
## Overview
The User Activity feature in this application allows users to view a summary of their recent financial activities, including both expenses shared with friends and group expenses. This feature is crucial for users to keep track of their financial engagements and obligations.

## Database Structure
The following tables are utilized to store user activities:

expense:

1. expensename: The name of the transaction.
2. total: The total amount of the expense.
3. creatoramount: The amount paid by the user who created the expense.
4. partneramount: The amount owed by the partner.
5. creatorid: ID of the user who paid the expense.
6. partnerid: ID of the partner involved in the expense.
7. createdon: The date the expense was created.

group_expenses:

group_name: The name of the group.
category: The category of the expense (e.g., food, transportation).
total_amount: The total amount for the group expense.
payer: The username of the person who paid.
date: The date the expense was created.

user_activity:

1. entity_id: The ID associated with either a friend or group activity.
2. activity_type: Specifies whether the activity is related to a friend or a group.
3. description: A brief description of the activity.
4. amount: The amount involved in the activity.
5. user_share: The amount owed or paid by the user.
6. date: The date of the activity.
Routes and Functionalities
/user_activity
Method: GET
Purpose: Displays the user's recent activities including both friend and group-related transactions.
Template: user_activity.html
Access: Only accessible if the user is logged in.
### Functionality:
Fetches both friend-related and group-related activities from the database.
Combines the data and displays it as a list with details such as the activity type, description, amount involved, and date.
If no activity history is found, an appropriate message is displayed.
The user can view their total expenses, bills paid, and bills owed with clear categorization.
### Error Handling
If the user is not logged in, they are redirected to the login page.
If no activities are found for the logged-in user, an informational message is displayed.

# Visualization Feature
## Visualization
The Visualization feature provides users with graphical representations of their expenses. This includes a bar chart displaying expenses across months and a pie chart showing the distribution of expenses by category for a selected month. These visual insights help users analyze their spending patterns effectively.

## Database Structure
The following tables are used to fetch data for visualizations:

expense:

1. expensename: The name of the transaction.
2. total: The total amount of the expense.
3. createdon: The date when the expense was created.
4. creatorid: The user who paid for the expense.

group_expenses:

1. category: The category of the expense.
2. total_amount: The total amount of the group expense.
3. payer: The username of the person who paid.
4. date: The date when the group expense was created.

Routes and Functionalities
/visualize

1. Method: GET and POST
2. Purpose: Provides options for visualizing the user’s expenses over time using bar charts and pie charts.
3. Template: visualize.html
4. Access: Only accessible if the user is logged in.

# Functionality:

Fetches both friend-related and group-related expenses data from the database.
Displays a bar chart for total expenses per month.
Allows users to select a specific month to generate a pie chart for that month’s expense categories.
On selecting a month, redirects to the /generate_pie_chart route.
/generate_bar_chart

Method: GET
Purpose: Generates a bar chart displaying the total expenses for each month.
Returns: An image of the bar chart.
Functionality:

Fetches the monthly expense data for both friend and group expenses.
Groups and sums the data by month.
Displays the total expenses per month in a bar chart with annotations.
/generate_pie_chart/[string:month](https://github.com/Bruhathi06/split-wise/wiki/Splitwise-Clone-Documentation/_edit)

Method: GET
Purpose: Generates a pie chart showing the distribution of expenses by category for a selected month.
Returns: An image of the pie chart.
Functionality:

* Fetches expense data for the selected month.
* Groups expenses by category and calculates the total for each category.
* Displays the data in a pie chart, showing the percentage distribution for each category.
*If the category is "Others," displays a detailed description of the expenses.
## Error Handling
* If the user is not logged in, they are redirected to the login page.
* If no data is available for the selected month, an appropriate message is displayed.
* If no expenses are found, the charts are not generated and a message is shown indicating no data is available.
## Visualization Examples
Bar Chart: Displays total expenses across different months.
Pie Chart: Allows users to select a month and displays a breakdown of expenses by category. If the category is "Others," additional descriptions are provided.

Documentation for Visualization and Styling of HTML and CSS

**Layout and Structure Grid Layout** 
Cards displayed in a 2-column grid (grid-template-columns: repeat(2, 1fr)). Responsive Design: Layout adjusts automatically for mobile screens with flexible grid.

**Background and Aesthetics Background Image** 
Set with background-image, blurred using filter: blur(5px) for a soft effect. Background Gradient: Added linear gradient for depth, combined with background image. Content Layering: Content appears above the blurred background using position: relative and z-index

**Card Design and Interactivity Card Style** 
Cards have a white background, rounded corners, box-shadow, and hover effects. 
Hover Effect: Cards move upwards (transform: translateY(-10px)) and show a stronger shadow.

Typography and Text Styling Font: Arial, sans-serif for clean readability. 
Text Shadow and Color: Text shadow used on headings for depth, with green color (#388e3c) for headings and links.

**Button and Link Styling Buttons**
 Green background with hover effect (#388e3c to #45a049). 
Links: Green color with underlined hover effect.

**Navigation and Layout Adjustments Centered Content**
 Flexbox used to center content (display: flex; justify-content: center; align-items: center;). 
Spacing: Adequate margins and paddings for readability.

**Overall Visual Enhancements Card Content**
 Each card includes an icon and heading, with hover interactivity. 
Back to Home Link: Positioned clearly for easy navigation.

**Mobile Responsiveness Grid Adjustments** 
Cards switch to single column on smaller screens. 
Text Size: Scalable font sizes for readability on mobile devices.

