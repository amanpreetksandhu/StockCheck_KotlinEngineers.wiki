## User Story 1: Search Locations & Inventories (by location name)
### Brief Description: User have the feature of searching inventory by name and category and of searching location by location name and city.

### Technical Description: 
Implemented a search bar on both the Locations and Inventory screens.
Use filtering logic to check if the entered query string matches any location’s name or city, or an inventory’s name or category.
The search is not case sensitive and updates results in real time

### Wireframe:  

## Locations:  
<img width="920" height="606" alt="image" src="https://github.com/user-attachments/assets/9b73a949-9d62-4741-848f-b5ac90e4471c" />

## Inventory:  
<img width="1194" height="772" alt="image" src="https://github.com/user-attachments/assets/e0ae669b-ad1c-4115-9958-fb45c5c66f39" />

## User Story 2: Notification for events on locations
### Brief Description:
As an employee managing multiple store locations, I want to receive notifications when my teammates make important changes to locations (like adding, editing, or deleting a location), so that we stay updated even if direct communication isn't possible or needed.

### Technical Description:
Implement a native Android notification system to alert users of key location events. Trigger notifications when:

* A location is added

* A location is edited (e.g., name, address, or contact details change)

* A location is deleted

**Notifications should:**

* Include the location name and the action performed

* Open the app when tapped (optional deep linking)

* Use the local broadcast or notification manager connected to DB changes

**Acceptance Criteria:**

* Notifications trigger on location creation, update, or deletion

* Each notification includes the location name and action type

* Notification appears even when the app is in the background

* Notification disappears after the user taps or swipes it

### Wireframe:  

<img width="1637" height="1197" alt="image" src="https://github.com/user-attachments/assets/4538258e-894e-4013-8ee0-f1c5120565c2" />






## User Story 3: User logout & keep the default user signed in
### Brief Description: The user can safely logout of the app and going back after logout will not take the user inside the app

### Technical Description: 
Implemented a logout function in the authentication flow.
Clear the stored authentication token data after user clicks logout.
After logout, redirect the user to the login screen and clicking the back button will then result in to take the user out of the app to default screen using popUpTo(0) {inclusive = true } inside navigation.

### Wireframe:  

<img width="1316" height="689" alt="image" src="https://github.com/user-attachments/assets/8215b5bd-45e6-4b26-b410-189fe4614f64" />

