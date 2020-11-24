
# About
**The document describes the five main use cases that the software is based on.<br> The document is intended to give a big picture of how to fulfill customer requirements and the overall structure of the system.**
<br>
<br>
<br>

***


|Login ||
|------|------------------------------------------------|
|  **Name**| Login control page|
| **Brief Description**  | User Login to the system |
| **Actors** |  Admin |
| **Pre-conditions** |  The admin already has a user name and password for the system, the user is on the login page |
| **Basic Flow** |  (1) Admin connects to the home page and click on admin login button<br>(2) System displays two inputs for user name and password, checkbox for 'admin connection', and 'restore password' button<br>(3) Admin insert his right detail and press the 'login' button. <br>(4) The system verifies the username and password.<br>(5) The system loads the relevant information for the adminfrom the database and opens the appropraite permission for the admin to add and view website's content.  <br>(6) The user is transferred to the system's admin page. |
| **Exception Flows**|(1) Admin insert false detail and press the 'login' button.<br>(2) The system will display an error message on the screen asking the user to retry with the correct details   |
| **Post-conditions**  |  The admin enters the system, all relevant information is uploaded from the database. |

***

| Home page||
|------|------------------------------------------------|
|  **Name**| Home page|
| **Brief Description**  | The landing page is the page that opens when you enter our site. |
| **Actors** |  Admin, customer |
| **Pre-conditions** |  The user enters the site, the home page opens, or the user is on the site and wants to return to the home page. |
| **Basic Flow** |  (1)	The promotions are displayed in the store, and a button that navigates to the page to the store.<br>(2) Alternating images of diamonds are displayed on the home page.<br>(3) A navigation bar that will allow you to switch between the website pages, the home page, the store, about the company and more.|
| **Exception Flows**| -  |
| **Post-conditions**  |  The user is on the home page, which means that the home page retrieved from the server is displayed to the user.|

***

| Schedule meeting||
|------|------------------------------------------------|
|  **Name**|  schedule meeting|
| **Brief Description**  | The user wants to schedule a meeting |
| **Actors** |  Mentor |
| **Pre-conditions** |   User logged in first and passed verification |
| **Basic Flow** | (1) The user chooses an option on the meeting scheduling button.<br>(2) The user selects a date from the calendar where he wants to make a meeting.<br>(3) The user selects the desired hour for the meeting from the schedule <br>(4) The user enters the username with which they want to make an appointment.<br>(5) The user enters a description for the meeting<br>(6) The meeting is stored in the database, and an invitation is sent to both parties.|
| **Exception Flows**| (1) The user enters a date that has already passed, the system will refuse to save the meeting and a message will be displayed to the user <br>(2)The system will suggest that the user begin the process of adding a meeting from the beginning.|
| **Post-conditions**  | (1) The meeting was set successfully<br>(2) the database was updated and the invitation passed to both parties.<br> The user sees the nature of the meeting.<br>(3)The user sees a table of appointments according to the date range he entered.<br>(4)The report will be provided in Excel Microsoft file.|


***

| Manage users||
|------|------------------------------------------------|
|  **Name**|  Manage users|
| **Brief Description**  | Allows the technical administrator to manage system users. |
| **Actors** |  Admin|
| **Pre-conditions** |  The user has administrator permission in the system and has logged in to the system as an admin. |
| **Basic Flow** |(1) The system identifies the specific admin and pulls the relevant data from DB.<br>(2) Admin has to choose between two options available: To edit users (add, change information like password or remove), and to modify permissions.<br>(3) Admin chooses from a list of system users the user he wants to make action over, or, chooses to create a new user.<br>(4) If he chooses an existing user, the system loads the relevant information for the admin from the database.<br>(5) Admin fills/changes the user information by clicking over an input pattern and inserting the relevant data.<br>(6) When finished inserting information, admin clicks the 'Save' or 'Create' button.<br>(7) The system saves the new/updated information in the database.|
| **Exception Flows**| <br>(1) Admin must enter the correct data type information (for example, he cannot enter a name in a date field). If so, the system shows an error message.<br>(2) The admin must save the information before closing the window|
| **Post-conditions**  |Relevant data is saved on the database and an appropriate message is shown for the admin. System route Admin back to the selection menu.|
