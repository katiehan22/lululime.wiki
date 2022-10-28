# Backend Routes
## API Endpoints

### `users`
+ `GET /api/users/:id` - returns user info
+ `POST /api/users` - create new user

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `reviews`
+ `POST /api/reviews` - creates a new review
+ `PATCH /api/reviews/:id` - edits a review
+ `DELETE /api/reviews/:id` - remove a review

### `products`
+ `GET /api/products` - returns all products
+ `GET /api/products/:id` - returns a product

### `cart_items`
+ `GET /api/cart_items` - returns all cart items
+ `POST /api/cart_items` - adds item to cart
+ `PATCH /api/cart_items/:id` - edits a cart item
+ `DELETE /api/cart_items/:id` - removes item from cart