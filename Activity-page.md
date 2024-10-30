**Activity Page Documentation**
**Overview**

The activity page in this application is a key feature that allows users to view a comprehensive history of their transactions, including individual expenses with friends and shared expenses in groups. This page helps users analyze spending patterns over time.

**User Stories**
As a user, I want to see the home page after I login.

**Acceptance Criteria:**
Upon logging in, users are redirected to the home page.
The home page should display a welcome message and options for navigation, including a link to the activity page for transaction history.
As a user, I want to view a detailed history of my past transactions so that I can keep track of my spending patterns over time.

**Acceptance Criteria:**

Users can view a chronological list of all past transactions, separated into individual and group expenses.
Each transaction entry should display details such as date, category, amount spent, and specific breakdowns for bills paid and owed.
The page should allow users to view transaction categories and trends to analyze their spending patterns.

Route: /activity
Method: GET
Purpose: Displays a history of all transactions (both friend-related and group-related) for the logged-in user.
Template Rendered: activity.html
Functionality
Redirect to Home Page Post-Login

Once logged in, the user is automatically redirected to the home page (home.html).
The home page includes options for users to navigate to the activity page, where they can view their transaction history.
Transaction History Retrieval

**Friend Transactions:**
 Fetches records from the expense table where the logged-in user is either the payer (creator) or the recipient (partner) of a transaction. This query retrieves:
Transaction name (expense name),
Amount spent,
Amount paid by the user,
Amount owed by the friend,
Transaction date,
Transaction category.
Group Transactions: Fetches records from the expenses table where the user belongs to a group. This query retrieves:
Group name,
Total amount spent in the group,
Split details showing how the expense was divided among members,
Transaction date,
Category of the expense.
Data Formatting

The function consolidates friend and group transactions into a single list, transactions, that is then passed to the activity.html template.
Each transaction is assigned a unique folder based on its category and is grouped under separate folders for easy access and visibility.
Rendering on Activity Page

The activity.html template displays each transaction under its respective folder (e.g., Food, Electricity).
Key transaction details—such as transaction name, amount spent, bills paid, bills owed, and date—are rendered in an organized format.
An optional summary chart visualizes the user's spending patterns.

**Template (activity.html) Structure**
The activity.html template uses Jinja to render transaction details under individual category folders:

Folder Layout by Category: Each transaction is grouped by its category, such as "Food," "Electricity," etc.
Transaction Details: Each folder displays:
Transaction name, amount spent, bills paid and owed, date, and the payer and payee names.
Visualization (Optional): A chart (using Chart.js or another visualization library) provides a graphical view of spending trends.