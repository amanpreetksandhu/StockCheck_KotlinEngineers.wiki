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
| User Authetication                           | Amanpreet          | 3      |
| CRUD Locations (all details of locations)    | Amanpreet          | 3      |
| CRUD Inventories (all details of Inventories)| Leonardo           | 4      |

---

### Sprint 2

| User Story                                     | Person Responsible  | Weight |
|------------------------------------------------|---------------------|--------|
| Search Inventory details                       | Amanpreet           | 3      |
| Search Locations details                       | Leonardo            | 3      |
| Stock Alerts                                   | Leonardo            | 4      |

---

### Sprint 3

| User Story                                          | Person Responsible  | Weight |
|-----------------------------------------------------|---------------------|--------|

---


