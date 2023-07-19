
![Untitled (2)](https://github.com/jibrahem/Polishy/assets/118121002/ce0fe25e-d7d0-4c79-958f-aaa56ab99a43)


# Backend Routes
## Reviews

GET /api/reviews/current
* Get the current users reviews

GET /api/polishes/:polishId/reviews
* Get the reviews that belong to a polish by polish id

POST /api/polishes/:polishId/reviews
* Create a review for a polish by polish id

PUT /api/reviews/:reviewId
* Update a review for a polish by polish id

DELETE /api/reviews/:reviewId
* Delete a review for a polish by review

## Shopping Cart

GET /api/cart
* Get the items in the cart

POST /api/cart
* Add/Update items into cart

DELETE /api/cart/delete
* Delete items in cart