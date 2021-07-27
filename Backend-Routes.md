## HTML 
* `GET /` `StaticPagesController#root`

---
## API Endpoints
### `users`
* `GET /api/users/:id` - returns user information
* `POST /api/users` - user sign up 

---
### `session`
* `POST /api/session` - user log in 
* `DELETE /api/session` - user log out

---
### `categories`
* `GET /api/category_id` - displays items in a specific category 

---
### `items`
* `GET /api/items` - displays all items
* `GET /api/items/:id` - shows an item 

---
### `cart_items`
* `GET /api/users/:user_id/items` - displays all items in user's cart
* `POST /api/users/:user_id/items` - adds item to the cart
* `PATCH /api/users/:user_id/items/:item_id` - edit item in the cart
* `DELETE /api/users/:user_id/items/:item_id` - deletes item in the cart

---
### `reviews`
* `GET /api/items/:item_id/reviews` - displays all reviews of an item
* `POST /api/items/:item_id/reviews` - creates a review 
* `PATCH /api/items/:item_id/reviews/:id` - edits a review
* `DELETE /api/items/:item_id/reviews/:id` - deletes a review

