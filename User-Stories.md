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

---

### Scenario: Adding a product with multiple categories
- **Description**: A user should be able to list a product under multiple categories to increase visibility and reach a wider audience.
  Given I am a registered user  
  When I create a product "Smartphone" with description "Latest model", categories "Electronics" and "Gadgets", 10 units available, valid until "2025-12-31", and price 800  
  Then the product should be listed with both categories

---

### Scenario: Updating product details
- **Description**: A user should be able to update an existing product's details such as description, price, and categories to keep the information up-to-date.
  Given I have a product "Smartphone"  
  When I update the product description to "Latest model with improved battery life"  
  Then the product details should be updated accordingly

---

### 2.2 Update Product
- **Description**: As a seller, I want to update the details of an existing product, such as the price or description, to keep the information accurate.
- **Expected Outcome**: The product details are updated, and buyers see the correct information.

---

### Scenario: User updates product description
- **Description**: A user should be able to update a product's description when there is new or improved information to share.
  Given I have a product "Smartphone"  
  When I update the product description to "Latest model with improved battery life"  
  Then the product description should be updated accordingly

---

### 2.3 Remove Product
- **Description**: As a seller, I want to remove a product from the platform if it is no longer available for sale.
- **Expected Outcome**: The product is deleted and no longer appears in search results or listings.

---

### Scenario: Removing a product from the platform
- **Description**: A user should be able to delete a product from the platform when it is no longer available or should be removed.
  Given I am a seller  
  When I delete the product "Smartphone"  
  Then the product should be removed from the platform and no longer appear in search results

---

## Product Search Scenarios

### 3.1 Search by Category
- **Description**: As a buyer, I want to search for products by category so I can find relevant items more easily.
- **Expected Outcome**: The system displays all products that belong to the selected category.

---

### Scenario: Search products by category and price range
- **Description**: Users should be able to search for products by category and filter the results by a specified price range.
  Given there are products in various categories and prices  
  When I search for products in the "Electronics" category with a price between 500 and 1500  
  Then I should only see products that match both filters

---

### 3.2 Search by Price Range
- **Description**: As a buyer, I want to filter products based on a price range to find items within my budget.
- **Expected Outcome**: The system shows only the products that fall within the selected price range.

---

### Scenario: Filter products by status
- **Description**: Users should be able to filter products by their availability status (active or ended).
  Given there are both active and ended products  
  When I filter for active products  
  Then I should only see products that are active

---

### 3.3 Search by Keywords
- **Description**: As a buyer, I want to search for products using keywords so I can find specific items quickly.
- **Expected Outcome**: The system returns a list of products that match the entered keywords.

---

### Scenario: Filter products by active status
- **Description**: Users should be able to filter for products that are currently active or no longer available.
  Given there are both active and ended products  
  When I filter for active products  
  Then I should only see products that are active


---

## Order Management Scenarios

### 4.1 Place an Order
- **Description**: As a buyer, I want to place an order for one or more products so I can purchase them.
- **Expected Outcome**: The system creates an order, assigns it a unique order ID, and stores the details of the purchased products.

---

### Scenario: Modify an order in processing state
- **Description**: Users should be able to modify an order while it is in the processing state.
  Given I have an order in "processing" state  
  When I update the order by adding another item  
  Then the order should reflect the updated items

---

### 4.2 Cancel an Order
- **Description**: As a buyer, I want to cancel my order before it is shipped in case I change my mind.
- **Expected Outcome**: The order is successfully canceled, and no payment is processed if it hasn’t been completed yet.

---

### Scenario: View order history by state
- **Description**: Users should be able to view their order history filtered by order state (processing, shipped, or finished).
  Given I am logged in as a user  
  When I request to view my order history filtered by "shipped" status  
  Then I should see only orders that have been shipped

---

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
