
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
| **Actors** |  Student, Mentor, Admin |
| **Pre-conditions** |  The user already has a user name and password for the system, the user is on the login page |
| **Basic Flow** |  (1) Client initiates this use case by selecting 'private area' on the Home website<br>(2) System displays two inputs for user name and password, checkbox for 'admin connection', and 'Login' button<br>(3) Client insert his right detail and press the 'login' button. <br>(4) The system verifies the username and password.<br>(5) The system loads the relevant information for the client from the database.  <br>(6) The user is transferred to the system's home page. |
| **Exception Flows**|(1) Client insert false detail and press the 'login' button.<br>(2) The system will display an error message on the screen asking the user to retry with the correct details   |
| **Post-conditions**  |  The user enters the system, all relevant information is uploaded from the database. |

***

| Wall||
|------|------------------------------------------------|
|  **Name**| Private wall page|
| **Brief Description**  | The user views the content and posts content on the wall. |
| **Actors** |  Student, Mentor |
| **Pre-conditions** |  The user has already logged into the system, the system has loaded the data to the wall |
| **Basic Flow** |  (1)	Client initiates this use case by selecting ' wall ' on the navbar<br>(2) System displays textbox input for writing a message and adding an image<br>(3) System displays the 5 latest posts And a button to view 5 more posts<br>(4) The user writes a message using the keyboard and publishes it by clicking the "Publish" button<br>(5)	The post will be displayed on the page along with date and time<br>(6)	The system saves the post on the database|
| **Exception Flows**| -  |
| **Post-conditions**  |  he user has posted his post and now his post is displayed on the wall.|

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
