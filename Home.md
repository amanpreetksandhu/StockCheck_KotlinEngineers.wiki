Welcome to the StockCheck_KotlinEngineers wiki!

# Project Proposal – CSTP 2205

Project Name: StockCheck  
Group Memebers: Amanpreet Kaur, Leonardo Pires 
GitHub Repo: https://github.com/amanpreetksandhu/StockCheck_KotlinEngineers  


---

## Project Scope

### Purpose  
The purpose of this project is to:
- Learn full-stack Android application development.
- Collaborate effectively using agile methodologies and Git.
- Study database and web service implementation.
- Solve real-world problems through a scalable inventory management solution.

### Project Description  
StockCheck is a mobile application designed to help businesses manage inventory and store locations efficiently. This app is for all types of businesses, small or large, and lets users keep track of products, stores, and stock levels in one place. Using AI predictions, it will alert the user to stock up on a particular inventory based on current trends.

The app includes:
- User authentication via employee ID.
- Store location management (address, manager contact info).
- Inventory management (items, quantity, price, warehouse location, etc.).
- Search functionality.
- AI-Powered Inventory Recommendations (future feature).

---

## Implementation Overview

### Database Design  
We will use *MongoDB* to store and manage structured documents for store locations and inventory items.

#### Collections:
- *Users*  
  - employeeID, name, password (hashed)
- *Stores*  
  - storeID, address, managerName, email, phone
- *Inventory*  
  - itemID, name, status, category, quantity, price, warehouseID, aisle, imageURL, storeID (FK)

---

### Web Service (Backend API)
We will use *Node.js with Express* to implement a RESTful API that connects the Android frontend to the database.

#### API Endpoints:

| Endpoint         | Method | Description                       |
|------------------|--------|-----------------------------------|
| /auth/signup     | POST   | Create new user                   |
| /auth/login      | POST   | Authenticate user                 |
| /stores/         | GET    | Fetch all stores                  |
| /stores/:id      | PUT    | Update store info                 |
| /inventory/      | GET    | Fetch inventory list              |
| /inventory/:id   | PATCH  | Update inventory item             |
| /inventory/      | POST   | Add new inventory item            |
| /inventory/:id   # | DELETE | Remove inventory item             |


---

## Tools & Configuration Management

| Tool                | Purpose                                      |
|---------------------|----------------------------------------------|
| *MongoDB*           | NoSQL database to store inventory and users  |
| *Node.js + Express* | Backend server + API                         |
| *Postman*           | API testing tool                             |
| *Git + GitHub*      | Version control and team collaboration       |
---

## Sprints

### Sprint 1

| User Story                                   | Person Responsible | Weight |
|----------------------------------------------|--------------------|--------|
| User Signup with Employee ID, Name, Password | Amanpreet          | 4      |
| UI design and mockup navigation              | Leonardo           | 3      |
| User login with Employee ID and password     | Sammuel (Amanpreet)| 3      |

---

### Sprint 2

| User Story                                     | Person Responsible  | Weight |
|------------------------------------------------|---------------------|--------|
| Add/Update/Delete Store & Inventory Info (CRUD)| Leonardo            | 3      |
| View the list of Store & Inventory             | Amanpreet           | 4      |
| Search Feature                                 | Sammuel             | 3      |

---

### Sprint 3

| User Story                                          | Person Responsible  | Weight |
|-----------------------------------------------------|---------------------|--------|
| AI-Powered Inventory Suggestions                    | Sammuel             | 4      |
| Add/Edit/Delete Inventory Items                     | Amanpreet           | 3      |
| Connect and display inventory from backend API      | Leonardo            | 3      |

---

## Meeting Minutes Template (Amanpreet) May 27, 2025

1. What have I contributed since the last time we met?

I arranged a meeting for the team to talk about the project. I also helped write the project proposal and started designing some of the app’s pages.

2. What will I contribute before the next time we meet?

I will work on adding the login feature for user authentication. I’ll also help the team with the signup part to make sure everything works well.

3. What am I stuck with that the team can help me with?

I need some help with designing a few parts of the app’s user interface. It would be great if someone could help with the layout and design ideas.

## Meeting Minutes Template (Leonardo)

1.What have I contributed since the last time we met?

I set up the workflow and helped define the main development priorities.

2.What will I contribute before the next time we meet?

I’ll work on designing the UI and planning the user flow.

3.What am I stuck with that the team can help me with?

I need help with how to add the AI feature to our system.



## Meeting Minutes Template (Amanpreet) June 3, 2025

1. What have I contributed since the last time we met?

I completed the full authentication flow, including both signup and login functionalities, on both the backend and frontend. This includes user input handling, API integration, UI updates, and navigation between screens.

2. What will I contribute before the next time we meet?

I will begin working on the Warehouse module, focusing on implementing full CRUD functionality—creating, reading, updating, and deleting warehouse records in the system.


3. What am I stuck with that the team can help me with?

I’m not currently facing any blockers, but I’d appreciate feedback on the authentication implementation and any suggestions before I move forward with the Warehouse CRUD.


## Meeting Minutes Template (Leonardo)

1. What have I contributed since the last time we met?

I have created flow diagrams outlining the user journey and explored multiple UI design options for implementation.

2. What will I contribute before our next time we meet?

I plan to develop a mockup navigation layout based on the Figma design, aligning it with the proposed user flow.

3. What am I stuck with that the team can help me with?

I would appreciate support in selecting the most user-friendly UI approach and guidance on how to refine and polish the design for a more professional look.


## Meeting Minutes Template (Amanpreet) June 10, 2025

1. What have I contributed since the last time we met?

I have completed sprint 1 which included frontend and backend authentication. I also finished the full backend CRUD for warehouse locations.

2. What will I contribute before our next time we meet?

I will be working on the frontend CRUD functionality for the Locations section.

3. What am I stuck with that the team can help me with?

I would appreciate some help with UI ideas and design for the Inventory Suggestions part of the app.

## Meeting Minutes Template (Leonardo) 

1. What have I contributed since the last time we met?

I completed the mockup navigation, defined the user flow across the app, and finalized the initial colour theme and UI structure for the client side.

2. What will I contribute before our next time we meet?

I will begin implementing the CRUD functionality for Sprint 2, focusing on store and product management to support the complete inventory system.

3. What am I stuck with that the team can help me with?

I’d appreciate feedback on whether additional elements or components are needed across the current screens to improve usability or user experience.
