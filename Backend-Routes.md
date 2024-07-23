# Routes
Backend uses the following api routes, each route should be proceeded with '/api'

## Users

### Get Current User:

* Method: GET
* URL: /api/session
* Returns information about the current logged-in user or null if no user is logged in.
### Log In User:

* Method: POST
* URL: /api/session
* Requires credential (email or username) and password in the request body.
* Returns user information upon successful login.
### Sign Up User:

* Method: POST
* URL: /api/users
* Creates a new user and logs them in.
* Requires firstName, lastName, email, username, and password in the request body.
## Spots:
### Get All Spots:

* Method: GET
* URL: /api/spots
* Returns all spots.
### Get Spots Owned by Current User:

* Method: GET
* URL: /api/spots/current
* Returns spots owned (created) by the current user.
### Get Spot Details:

* Method: GET
* URL: /api/spots/:spotId
* Returns details of a specific spot by spotId.
### Create Spot:

* Method: POST
* URL: /api/spots
* Creates a new spot.
* Requires address, city, state, country, lat, lng, name, description, and price in the request body.
### Add Image to Spot:

* Method: POST
* URL: /api/spots/:spotId/images
* Adds an image to a spot specified by spotId.
* Requires url and preview in the request body.
### Edit Spot:

* Method: PUT
* URL: /api/spots/:spotId
* Updates details of a spot specified by spotId.
* Requires address, city, state, country, lat, lng, name, description, and price in the request body.
### Delete Spot:

* Method: DELETE
* URL: /api/spots/:spotId
* Deletes a spot specified by spotId.
## Reviews:
### Get All Reviews by Current User:

* Method: GET
* URL: /api/reviews/current
* Returns all reviews written by the current user.
### Get All Reviews by Spot ID:

* Method: GET
* URL: /api/spots/:spotId/reviews
* Returns all reviews belonging to a spot specified by spotId.
### Create Review for Spot:

* Method: POST
* URL: /api/spots/:spotId/reviews
* Creates a new review for a spot specified by spotId.
* Requires review and stars in the request body.
### Add Image to Review:

* Method: POST
* URL: /api/reviews/:reviewId/images
* Adds an image to a review specified by reviewId.
* Requires url in the request body.
### Edit Review:

* Method: PUT
* URL: /api/reviews/:reviewId
* Updates a review specified by reviewId.
* Requires review and stars in the request body.
### Delete Review:

* Method: DELETE
* URL: /api/reviews/:reviewId
* Deletes a review specified by reviewId.
## Bookings:
### Get All Bookings by Current User:

* Method: GET
* URL: /api/bookings/current
* Returns all bookings made by the current user.
### Get All Bookings by Spot ID:

* Method: GET
* URL: /api/spots/:spotId/bookings
* Returns all bookings for a spot specified by spotId.
### Create Booking for Spot:

* Method: POST
* URL: /api/spots/:spotId/bookings
* Creates a new booking for a spot specified by spotId.
* Requires startDate and endDate in the request body.
### Edit Booking:

* Method: PUT
* URL: /api/bookings/:bookingId
* Updates a booking specified by bookingId.
* Requires startDate and endDate in the request body.
### Delete Booking:

* Method: DELETE
* URL: /api/bookings/:bookingId
* Deletes a booking specified by bookingId.
## Images:
### Delete Spot Image:
* Method: DELETE
* URL: /api/spot-images/:imageId
* Deletes an image for a spot specified by imageId.