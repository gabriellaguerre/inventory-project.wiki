# User Stories

## Users

### Sign up

* Admin will sign up an unregistered and unauthorized user up for the website via a sign-up form.
  * When Admin is on the `/signup` page:
    * Admin will enter the employeeID number, the access level, and a password on a clearly laid out form.
  * When Admin enters invalid data on the sign-up form:
    * The website will inform Admin of the validations that failed to pass, and repopulate the form with valid entries (except my password).
    * So that Admin can try again without needing to refill forms they entered valid data into.

### Log in   

* As a registered and authorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my employeeID number and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the login form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the login form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo Admin and Demo Employee

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo Admin or Demo Employee button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying a login form.
      * So that I can easily log out to keep my information secure.

## Items

### Create Items

* As a logged in Admin user, I want to be able to create new items.
  * When I'm on the `/new-item` page:
    * I can create and submit a new item.
      * So that I can add a new item in the inventory.

### Viewing Items

* As a logged in user (admin/employee), I want to be able to view a selection of the inventory items.
  * When I'm on the `/items` page:
    * I can view the list of all items in inventory.
    
* As a logged in user, I want to be able to view a specific item and its associated suppliers, request forms and purchase orders.
  * When I'm on the `/items/:itemId` page:
    * I can view the content of the item, as well as the associated suppliers, request forms and purchase orders.
      * So that I can read and better understand the flow of items in inventory.

### Updating Items

* As a logged in Admin user, I want to be able to edit my itemss by clicking an Edit button associated with the item.
  * When I'm on the `/items`, `/items/:itemId`, or `/users/:userId/items` pages:
    * I can click "Edit" to make permanent changes to items I have created.
      * So that I can fix any errors I make in the items data.

### Deleting Items

* As a logged in Admin user, I want to be able to delete my items by clicking a Delete button associated with the item anywhere that item appears.
  * When I'm on the `/items`, `/items/:itemId`, or `/users/:userId/items` pages:
    * I can click "Delete" to permanently delete an item I have created.
      * So that I can easily remove items I no longer want.

## Suppliers

### Create Suppliers

* As a logged in Admin user, I want to be able to add new suppliers for items.
  * When I'm on the `/items`, `/items/:itemId` or `/suppliers` page:
    * I can create and submit a new supplier.
      * So that I can have a list of suppliers that offer the same type of item.

### Viewing Suppliers

* As a logged in user, I want to be able to view the suppliers.
  * When I'm on the `/suppliers` or `/suppliers/:supplierId` page:
    * I can view all of the suppliers and the items they offer.
      
### Updating Suppliers

* As a logged in Admin user, I want to be able to edit suppliers by clicking an Edit button associated with the supplier on the item that supplier appears.
  * When I'm on the `/suppliers`, `/suppliers/:supplierId`, `/items/:itemId`, or `/users/:userId/suppliers` pages:
    * I can click "Edit" to make permanent changes to suppliers I have created.
      * So that I can fix any errors I make in the supplier's data.

### Deleting Suppliers

* As a logged in Admin user, I want to be able to delete suppliers by clicking a Delete button associated with the supplier on the item that supplier appears.
  * When I'm on the `/suppliers`, `/suppliers/:supplierId`, `/items/:itemId`, or `/users/:userId/suppliers` pages:
    * I can click "Delete" to permanently delete a supplier I have created.
      * So that I can easily remove suppliers I no longer want.

## Requests

### Creating Requests

* As a logged in user, I want to be able to create a request for an item.
  * When I'm on the `/items`, `/items/:itemId`, or `/users/:userId/items` pages:
    * I can click a request button to create a request.

### Deleting Requests

* As a logged in user, I want to be able to delete a request that I previously created.
  * When I'm on the `/items`, `/items/:itemId`, or `/users/:userId/items` pages:
    * I can click the delete request button delete a request.


## Purchase Orders

### Create Purchase Orders

* As a logged in user, I want to be able to create a purchase order to order items that are low in stock
  * When I'm on the `/items`, `/items/:itemId`, or `/users/:userId/items` pages:
    * I can click a purchase order button to create a purchase order.

### Editing Purchase Orders

* As a logged in user, I want to be able to edit a purchase order in the event I don't receive the quantity of items listed in the purchase order.
  * When I'm on the `/items`, `/items/:itemId`, or `/users/:userId/items` pages:
    * I can click an edit purchase order button to make adjustments to existing purchase orders.

