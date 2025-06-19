### User Story 1: User Signup
**Brief Description**: As a new employee, I want to sign up using my first name, last name, employee ID, and password, so that I can create an account and access the app features.

**Technical Description: **
1. UI
* Three fields for: Email, Employee ID, Password,
* Button for Sign Up
* Navigation Link to Login page

2. Logic
On sign-up button click:
* Validate all fields are filled
* Save user data to MongoDB database
* Direct to Home screen


**Wireframes: **

### User Story 2: User Login
**Brief Description: **
As a returning employee, I want to log in using my employee ID and password so I can securely access my account and see the locations page at first.

**Technical Description:**
1. UI
* Three fields for: Employee ID, Password
* Button for Login
* Navigation Link to Sigup page if the user is new

2. Logic
On login button click: 
* Validate all fields are filled
* Compare with entered values
* If matched, send the user to home(location screen)
* If not matched, show error message
**Wireframes: **

![image](https://github.com/user-attachments/assets/599d0aab-040b-4667-a8ae-9b7a0edde461)


### User Story 3: CRUD - Inventory

As a user of the StockCheck app, I want to be able to view, add, edit, and delete inventory items from the Inventory tab, so I can easily manage my stock in real time and keep the inventory information up to date.

The Inventory tab was implemented with a user-friendly interface using Jetpack Compose. The screen is connected to a ViewModel that handles the logic for creating, updating, and deleting items. Data is temporarily stored in a local list for Sprint 1, but the structure is already prepared for integration with a database. The code follows MVVM architecture and includes components for item display, add/edit dialogs, and reusable UI elements for consistent styling.


![Captura de tela 2025-06-17 150052](https://github.com/user-attachments/assets/152596db-2ac7-44a7-86bf-9f301800d43a)
