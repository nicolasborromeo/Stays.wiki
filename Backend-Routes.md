# Routes
Stays uses the following api routes, each route should be proceeded with '/api'

# Users
* `/users/` 'POST' creates a new user
* `/users/` 'GET' returns all users

# Session
* `/session/` 'POST' logins with credentials and password
* `/session/` 'DELETE' logs out the user
* `/session/ `'GET' restores session user

# Spots
* `/spots/` 'GET' gets all Spots
* `/spots/current` 'GET' gets all spots owned by current user
* `/spots/` 'POST' creates a new Spot
* `/spots/:id` 'GET' get a Spot by ID, including that spot's images, reviews and owner data
* `/spots/:id` 'PUT' edits a user's Spot
* `/spot/:id` 'DELETE' Delete a user's Spots
* `/spots/:spotId/reviews` 'GET' get's all spot's reviews
* `/spots/:spotId/bookings` 'GET' get's all spot's bookings
* `/spots/:spotId/images` 'POST' adds an image to the spot
* `/spots/:spotId/reviews` 'POST' adds a review to the spot
* `/spots/:spotId/bookings` 'POST' creates a booking for a spot

# Reviews
* `/reviews/` 'GET' gets all reviews
* `/reviews/current` 'GET' gets all reviews from current user
* `/reviews/:reviewId` 'DELETE' deletes the user's review by review ID
* `/reviews/:reviewId/images` 'POST' adds an image to a specific review
* `/:reviewId` 'PUT' adits a review by ID

