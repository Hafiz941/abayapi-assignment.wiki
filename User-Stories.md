# Scenarios for aBay RESTFul API

## User Management Scenarios

### 1.1 User Creation
- **Description**: As an admin, I want to create a new user by providing a name, username, and email address so they can access the system.
- **Expected Outcome**: 
  - A new user is successfully created.
  - The system assigns them a unique ID.

---

### Scenario: Admin creates a new user
- **Description**: An admin should be able to create a new user by providing their name, username, and email.
  Given I am an admin  
  When I create a new user with name "John Doe", username "johndoe", and email "john.doe@example.com"  
  Then the user should be created successfully  

---

### Scenario: End user registers an account
- **Description**: A new user should be able to register an account with a name, username, and email.
  Given I am a new user  
  When I register with name "Alice Smith", username "aliceS", and email "alice@example.com"  
  Then my account should be created successfully  

---

### Scenario: User profile update
- **Description**: A user should be able to update their profile information such as name, username, or email.
  Given I am a registered user with username "aliceS"  
  When I update my name to "Alice M. Smith"  
  Then my profile should reflect the new name  

---

### 1.2 User Deletion
- **Description**: As an admin, I want to delete a user from the system to remove inactive or unwanted accounts.
- **Expected Outcome**: 
  - The user is successfully removed.
  - All their associated data (such as orders and products) is deleted.

#### Scenario: Admin deletes a user
- **Description**: An admin should be able to delete a user from the system, removing all their associated data.
  Given I am an admin  
  When I delete the user "aliceS"  
  Then the user "aliceS" should be removed from the system  


## Product Management Scenarios

### 2.1 Add Product
- **Description**: As a seller, I want to add a new product to the platform by providing details like the title, description, price, and category so buyers can view and purchase it.
- **Expected Outcome**: The product is successfully listed on the marketplace with a unique product ID.

### 2.2 Update Product
- **Description**: As a seller, I want to update the details of an existing product, such as the price or description, to keep the information accurate.
- **Expected Outcome**: The product details are updated, and buyers see the correct information.

### 2.3 Remove Product
- **Description**: As a seller, I want to remove a product from the platform if it is no longer available for sale.
- **Expected Outcome**: The product is deleted and no longer appears in search results or listings.

---

## Product Search Scenarios

### 3.1 Search by Category
- **Description**: As a buyer, I want to search for products by category so I can find relevant items more easily.
- **Expected Outcome**: The system displays all products that belong to the selected category.

### 3.2 Search by Price Range
- **Description**: As a buyer, I want to filter products based on a price range to find items within my budget.
- **Expected Outcome**: The system shows only the products that fall within the selected price range.

### 3.3 Search by Keywords
- **Description**: As a buyer, I want to search for products using keywords so I can find specific items quickly.
- **Expected Outcome**: The system returns a list of products that match the entered keywords.

---

## Order Management Scenarios

### 4.1 Place an Order
- **Description**: As a buyer, I want to place an order for one or more products so I can purchase them.
- **Expected Outcome**: The system creates an order, assigns it a unique order ID, and stores the details of the purchased products.

### 4.2 Cancel an Order
- **Description**: As a buyer, I want to cancel my order before it is shipped in case I change my mind.
- **Expected Outcome**: The order is successfully canceled, and no payment is processed if it hasn’t been completed yet.

### 4.3 View Order History
- **Description**: As a buyer, I want to see a list of my past orders so I can track my purchases.
- **Expected Outcome**: The system displays all previously placed orders with details like date, total cost, and status.

---

## Payment Scenarios

### 5.1 Make a Payment
- **Description**: As a buyer, I want to make a payment for my order using different payment options like credit card or PayPal.
- **Expected Outcome**: The payment is successfully processed, and the order status is updated to "Paid."

### 5.2 Payment Failure Handling
- **Description**: As a buyer, I want to be notified if my payment fails so I can retry or choose another method.
- **Expected Outcome**: The system alerts the buyer about the failed payment and allows them to try again.

---

## Shipping and Delivery Scenarios

### 6.1 Track Order Status
- **Description**: As a buyer, I want to track the status of my order to see if it has been shipped or delivered.
- **Expected Outcome**: The system shows the current status of the order (e.g., "Processing," "Shipped," "Delivered").

### 6.2 Update Shipping Address
- **Description**: As a buyer, I want to update my shipping address before my order is shipped in case I need to change it.
- **Expected Outcome**: The system updates the shipping details and applies the change to the order if it hasn't been processed yet.
