
# About
**The document describes the five main use cases that the software is based on.<br> The document is intended to give a big picture of how to fulfill customer requirements and the overall structure of the system.**
<br>
<br>
<br>

***


|Login ||
|------|------------------------------------------------|
|  **Name**| Login page|
| **Brief Description**  | Admin authentication for Logging in to the system |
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
| **Exception Flows**| - |
| **Post-conditions**  |  The user is on the home page, which means that the home page retrieved from the server is displayed to the user.|

***

| Virtual store||
|------|------------------------------------------------|
|  **Name**| Virtual store|
| **Brief Description**  | The virtual store page, allows you to view items, search and filter for relevant intems. |
| **Actors** |  Customer|
| **Pre-conditions** |   User logged in first and passed verification |
| **Basic Flow** | (1) The user enters the virtual store.<br>(2) Selected packages and diamonds are presented to the user.<br>(3) The user can search for a desired item or group of items that meets the advanced search, or filter the item by some categorical selection. <br>(4) For each product, the user will receive the extended product items, and suggestions for similar packages in stock.|
| **Exception Flows**| Search engine didn't find the relevant item, and asks the user to try again|
| **Post-conditions**  | The user is in the virtual store, all the items in the store are displayed to him. The user can search for a particular item and even get sorted results in ascending order.|

***

|About us||
|------|------------------------------------------------|
|  **Name**|About us|
| **Brief Description**  |  A screen about the company, years of experience and a summary of company workers in Israel and around the world. |
| **Actors** |  Customer|
| **Pre-conditions** |  The user clicks on the About page, via the navigation bar on the home page. |
| **Basic Flow** |(1) The user receives information about the company. <br>(2) The user sees a page of frequently asked questions in the company, company policy and more.<br>(3) The user can contact the company, by leaving a minimum number of details to call.|
| **Exception Flows**| - |
| **Post-conditions**  |The user received the information about the company / left his contact details or questions to admin and get an appropriate imformative message. |

***

| Admin screen ||
|------|------------------------------------------------|
|  **Name**| Admin screen |
| **Brief Description**  | Allows the administrator to manage website from the logistic side as well as from the marketing side. |
| **Actors** |  Admin|
| **Pre-conditions** |  The user has an administrator permission in the system and has logged in to the system as an admin. |
| **Basic Flow** |(1) The system identifies the specific admin and pulls the relevant data from DB.<br>(2) Admin has to choose between two options available: To edit users (add, change information like password or remove), and to modify permissions.<br>(3) Admin chooses from a list of system users the user he wants to make action over, or, chooses to create a new user.<br>(4) If he chooses an existing user, the system loads the relevant information for the admin from the database.<br>(5) Admin fills/changes the user information by clicking over an input pattern and inserting the relevant data.<br>(6) When finished inserting information, admin clicks the 'Save' or 'Create' button.<br>(7) The system saves the new/updated information in the database.|
| **Exception Flows**| <br>(1) Admin must enter the correct data type information (for example, he cannot enter a name in a date field). If so, the system shows an error message.<br>(2) The admin must save the information before closing the window|
| **Post-conditions**  |Relevant data is saved on the database and an appropriate message is shown for the admin. System route Admin back to the selection menu.|