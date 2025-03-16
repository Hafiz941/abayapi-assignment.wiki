## API Endpoints

### User Management
- **POST /login**: User login
- **POST /register**: User registration

### Product Management
- **GET /products**: Retrieve all products
- **GET /products/{productId}**: Retrieve a single product
- **POST /products**: Create a new product
- **PUT /products/{productId}**: Update a product
- **DELETE /products/{productId}**: Delete a product

### Category Management
- **GET /categories**: Retrieve all categories
- **GET /categories/{categoryId}**: Retrieve a single category
- **POST /categories**: Create a new category
- **PUT /categories/{categoryId}**: Update a category
- **DELETE /categories/{categoryId}**: Delete a category

### Order Management
- **POST /orders**: Create a new order
- **GET /orders**: Retrieve all orders
- **GET /orders/{orderId}**: Retrieve a single order
- **PUT /orders/{orderId}**: Update an order
- **DELETE /orders/{orderId}**: Delete an order

### Product Search
- **GET /products/search**: Search for products