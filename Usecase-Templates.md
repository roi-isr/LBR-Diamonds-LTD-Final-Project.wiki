
# About
**The document describes the five main use cases that the software is based on.<br> The document is intended to give a big picture of how to fulfill customer requirements and the overall structure of the system.**
<br>
<br>
<br>

***


| Login Page ||
|------|------------------------------------------------|
|  **Name**| Login Page|
| **Brief Description**  | Admin authentication for Logging into the system |
| **Actors** |  Admin |
| **Pre-conditions** |  The admin already has a user name and password for the system, the user is on the login page |
| **Basic Flow** |  (1) Admin connects to the home page and click on admin login button<br>(2) System displays two inputs for user name and password, a checkbox for 'admin connection', and 'restore password' button<br>(3) Admin insert his right detail and press the 'login' button. <br>(4) The system verifies the username and password.<br>(5) The system loads the relevant information for the admin from the database and opens the appropriate permission for the admin to add and view the website's content.  <br>(6) The user is transferred to the system's admin page. |
| **Exception Flows**|(1) Admin insert false detail and press the 'login' button.<br>(2) The system will display an error message on the screen asking the user to retry with the correct details   |
| **Post-conditions**  |  The admin enters the system, all relevant information is uploaded from the database. |

***

| Home Page||
|------|------------------------------------------------|
|  **Name**| Home Page|
| **Brief Description**  | The landing page is the page that opens when you enter our site. |
| **Actors** |  Admin, customer |
| **Pre-conditions** |  The user enters the site, the home page opens, or the user is on the site and wants to return to the home page. |
| **Basic Flow** |  (1)	The promotions are displayed in the store, and a button that navigates to the page to the store.<br>(2) Alternating images of diamonds are displayed on the home page.<br>(3) A navigation bar that will allow you to switch between the website pages, the home page, the store, about the company page, and more.|
| **Exception Flows**| - |
| **Post-conditions**  |  The user is on the home page, which means that the home page retrieved from the server is displayed to the user.|

***

| Virtual Store||
|------|------------------------------------------------|
|  **Name**| Virtual Store|
| **Brief Description**  | The virtual store page, allows you to view items, search, and filter for relevant items. |
| **Actors** |  Customer|
| **Pre-conditions** |   User logged in first and passed verification |
| **Basic Flow** | (1) The user enters the virtual store.<br>(2) Selected packages and diamonds are presented to the user.<br>(3) The user can search for a desired item or group of items that meet the advanced search or filter the item by some categorical selection. <br>(4) For each product, the user will receive the extended product items and suggestions for similar packages in stock.|
| **Exception Flows**| Search engine didn't find the relevant item and asks the user to try again|
| **Post-conditions**  | The user is in the virtual store, all the items in the store are displayed to him. The user can search for a particular item and even get sorted results in ascending order.|

***

|About Us||
|------|------------------------------------------------|
|  **Name**|About Us|
| **Brief Description**  |  A screen about the company, years of experience, and a summary of company workers in Israel and around the world. |
| **Actors** |  Customer|
| **Pre-conditions** |  The user clicks on the About page, via the navigation bar on the home page. |
| **Basic Flow** |(1) The user receives information about the company. <br>(2) The user sees a page of frequently asked questions in the company, company policy, and more.<br>(3) The user can contact the company, by leaving a minimum number of details to call.|
| **Exception Flows**| - |
| **Post-conditions**  |The user received the information about the company / left his contact details or questions to admin and get an appropriate informative message. |

***

| Admin Screen ||
|------|------------------------------------------------|
|  **Name**| Admin Screen |
| **Brief Description**  | Allows the administrator to manage the website from the logistic side as well as from the marketing side. |
| **Actors** |  Admin|
| **Pre-conditions** | The user has administrator permission in the system and has logged in to the system as an admin. |
| **Basic Flow** |(1) The system identifies the specific admin and pulls the relevant data from DB.<br>(2) Admin has to choose between some options available: To edit stock and delivery information (add, change information like password or remove), and show reports and data.|
| **Exception Flows**|(1) In data add and edit mode, the admin must enter the correct data type information (for example, he cannot enter a name in a date field). If so, the system shows an error message.<br>(2) The admin must save the information before closing the window.|
| **Post-conditions**  |In data add and edit mode, all the relevant data is saved on the database and an appropriate message is shown for the admin. System route Admin back to the admin selection menu.|