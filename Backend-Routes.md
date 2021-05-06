## HTML
* `Get /` `StaticPageController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns a single user, their properties, and their reservations
* `POST /api/users/` - creates a new user at sign up and returns the current user information


Notes: User data will primarily be interacted with at time of sign up and log in. Data returned will include any reservations and properties associated to the current user.


### `session`
* `POST /api/session` - logs in the user and returns their information
* `DELETE /api/session` - logs the user out

### `properties`
* `GET /api/properties/:id` - returns the information for a single property's details page. This will include the user data for the owner of the property, the address, any reviews, any reservations for the property, and any associated amenities.
* `GET /api/properties/search` - custom route that will use user entered information in the request's body to return properties matching the criteria. Enough data to populate the search page will be provided. This data will include information for the address, amenities, and property amenities slices of state. Additional information will be fetched when a property's detailed page is launched.

Notes: Data requests for an individual property will include data from several other slices of state including reviews, amenities, reviews, and owner. All this information is required for the detailed views page. A sample of the property information will be used for the more general search page.

### `reservations`
* `GET /api/users/:user_id/reservations` - returns the reservation data related to the current user
* `POST /api/reservations` - creates a new reservation and returns the information about the reservation for the current user
* `PATCH /api/reservations/:reservation_id` - edits the single reservation and returns the new information
* `DELETE /api/reservations/:reservation_id` - deletes the specified reservation

Notes: Reservations for a specific property will be included as a part of the request for that property's data. No separate request will need to be made for the reservations on their own.

### `reviews`
* `GET /api/users/:user_id/reviews` - returns the review data related to the current user
* `POST /api/reviews` - creates a new review and returns the information about the review for the current user
* `PATCH /api/reviews/:reviews_id` - edits the single review and returns the new information
* `DELETE /api/reviews/:reviews` - deletes the specified review

Notes: Reviews for a specific property will be included as a part o the request for that property's data. No separate request will need to be made for the reviews on their own.
### `addresses`

### `cities`
* `GET /api/cities` - returns all the cities associated to the database for users to select from at time of user search from the home page. 

### `states`
* `GET /api/states` - returns all the cities associated to the database for users to select from at time of user search from the home page.


Additional Notes
Routes were not added for the addresses, amenities, and property amenities slices of state. This is because these slices will be populated only from routes related to the properties slice. The addresses, amenities, and property amenities data are not required alone at any time.

