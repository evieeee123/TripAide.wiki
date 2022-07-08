# Backend Routes

## HTML
+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `reviews`
+ `POST /api/reviews` - create a review
+ `PATCH /api/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - remove a review

### `cities`
+ `GET /api/cities` - return relevant spots, hotels, restaurants

### `spots`
+ `GET /api/spots/:spot_id` - return a specific spot

### `hotels`
+ `GET /api/hotels/:hotel_id` - return a specific hotel

### `restaurants`
+ `GET /api/restaurants/:restaurant_id` - return a specific restaurant

### `spotslist`
+ `GET /api/spotslist/:spotlist_id` - return a list of spots

### `hotelslist`
+ `GET /api/hotelslist/:hotellist_id` - return a list of hotels

### `restaurantslist`
+ `GET /api/reataurantslist/:restaurantlist_id` - return a list of restaurants

