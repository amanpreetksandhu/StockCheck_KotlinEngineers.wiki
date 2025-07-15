## User Story 1: CRUD Locations
### Brief Description: 
As a user, I want to be able to add, view, edit, and delete warehouse locations so that I can manage where inventory is stored.

### Technical Description: 
Implemeted a Location data class model, created backend API endpoints to support CRUD(create, read, update and delete) functions. Built frontend screens(list of all locations on the location screen, adding a new location screen, editing an existing location screen, deleting a location(using confirmation dialog box)), connecting frontend to backend using locationViewModel.
 API 
### Wireframe:

<img width="1080" height="501" alt="image" src="https://github.com/user-attachments/assets/174de2b1-794f-47a5-809c-6d94015fed45" />




## User Story 2: Add Inventory image & details
### Brief Description: 
As a user of the StockCheck app, I want to see an image of my product along with a summary of all its details in one place, so I can access everything I need quickly and communicate more effectively.

### Technical Description: 
Display a dedicated screen that shows all relevant fields of the selected inventory item:

* Product image (stored locally or by URI)

* Name, description, category, quantity, price, location, status

This screen should be read-only and accessible by tapping on the arrow next to the item name in the inventory screen. It should follow the app's current navigation and UI style.

**Acceptance Criteria:**

* Tapping an item name opens the detail screen

* All item data is correctly displayed

* Image loads properly or fallback if missing

* Matches the design from the Figma reference

### Wireframe:

![image](https://github.com/user-attachments/assets/09385767-10e2-42b3-9e1c-0221328d2926)


## User Story 3: Stock Alerts
### Brief Description:
As an employee working with a shared inventory, I want to receive notifications when my teammates make important changes (like adding, editing, or deleting items), so that we stay aligned even if direct communication isn't possible or needed.


### Technical Description:

Implement a native Android notification system to alert users of key inventory events.
Trigger notifications when:

* An item is added

* An item is edited (e.g., quantity, location, or price changes)

* An item is deleted

**Notifications should:**

* Include the item name and the action performed.

* Open the app when tapped (optional deep linking).

* Use the local broadcast or notification manager connected to DB changes.

**Acceptance Criteria:**

* Notifications trigger on item creation, update, or deletion

* Each notification includes the item name and action type

* Notification appears even when the app is in the background

* Notification disappears after the user taps or swipes it

### Wireframe:

![image](https://github.com/user-attachments/assets/f438f0f5-84dc-4a4b-a144-9df6944bdffa)

