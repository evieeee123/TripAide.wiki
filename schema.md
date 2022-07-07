# Postgres Database Schema

## `users`

column name| data type | details
:---------- | :---------: | :----------: 
`id` | integer | not null, primary key   
`username`  | string  | not null, indexed, unique     
`email`   | string   | not null, indexed, unique        
`password_digest`    | string    | not null
`session_token`    | string    | not null, indexed, unique 
`created_at`    | datetime    | not null 
`updated_at`    | datetime    | not null  

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many reviews`
* `has_many likes`

## `reviews`  

column name| data type | details
:---------- | :---------: | :----------: 
`id` | integer | not null, primary key   
`author_id`  | integer  | not null, indexed, foreign key
`do_id`  | integer  | not null, indexed, foreign key 
`stay_id`  | integer  | not null, indexed, foreign key 
`eat_id`  | integer  | not null, indexed, foreign key  
`review_title`   | text   | not null     
`review_body`   | text   | not null        
`created_at`    | datetime    | not null 
`updated_at`    | datetime    | not null  

* `author_id` references `users`
* index on `author_id`
* `do_id` references `spots`
* index on `do_id`
* `stay_id` references `hotels`
* index on `stay_id`
* `eat_id` references `restaurants`
* `belongs_to author`
* `belongs_to eat`
* `belongs_to do`
* `belongs_to stay`


## `cities`

column name| data type | details
:---------- | :---------: | :----------: 
`id` | integer | not null, primary key   
`cityname`  | string  | not null, indexed, unique     
`city_info_title`   | text   | not null  
`city_info_body`   | text   | not null 
`city_do`   | text   | not null
`city_stay`   | text   | not null
`city_eat`   | text   | not null        
`created_at`    | datetime    | not null 
`updated_at`    | datetime    | not null 

* `has_many spots`
* `has_many hotels`
* `has_many restaurants`
* `has_many photos`


## `spots`

column name| data type | details
:---------- | :---------: | :----------: 
`id` | integer | not null, primary key
`city_id`  | integer  | not null, indexed, foreign key   
`spotname`  | string  | not null, indexed, unique     
`spot_time`   | text   | not null  
`spot_info_body`   | text   | not null
`spot_duration`   | text   | not null 
`longtitude`   | float   | not null 
`latitude`   | float   | not null   
`created_at`    | datetime    | not null 
`updated_at`    | datetime    | not null 

* `has_many reviews`
* `has_many photos`
* `belongs_to cities`


## `hotels`

column name| data type | details
:---------- | :---------: | :----------: 
`id` | integer | not null, primary key   
`city_id`  | integer  | not null, indexed, foreign key
`hotelname`  | string  | not null, indexed, unique     
`hotel_info_body`   | text   | not null
`property_amenities`   | text   | not null 
`room_features`   | text   | not null 
`longtitude`   | float   | not null 
`latitude`   | float   | not null
`created_at`    | datetime    | not null 
`updated_at`    | datetime    | not null 

* `has_many reviews`
* `has_many photos`
* `belongs_to cities`


## `restaurants`

column name| data type | details
:---------- | :---------: | :----------: 
`id` | integer | not null, primary key
`city_id`  | integer  | not null, indexed, foreign key   
`restaurantname`  | string  | not null, indexed, unique     
`restaurant_time`   | text   | not null  
`restaurant_info_body`   | text   | not null
`restaurant_price_range`   | text   | not null 
`restaurant_cuisines`   | text   | not null
`restaurant_special_diets`   | text   | not null
`restaurant_meals`   | text   | not null
`longtitude`   | float   | not null 
`latitude`   | float   | not null
`created_at`    | datetime    | not null 
`updated_at`    | datetime    | not null 

* `has_many reviews`
* `has_many photos`
* `belongs_to cities`

## `photos`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`city_id` | integer | not null, indexed, foreign key
`spot_id` | integer | not null, indexed, foreign key
`hotel_id` | integer | not null, indexed, foreign key
`restaurant_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `belong_to city`
* `belong_to spot`
* `belong_to hotel`
* `belong_to restaurant`

## `likes` (bonus) 

column name| data type | details
:---------- | :---------: | :----------: 
`id` | integer | not null, primary key   
`user_id`  | integer  | not null, indexed, foreign key
`spot_id`  | integer  | not null, indexed, foreign key 
`hotel_id`  | integer  | not null, indexed, foreign key 
`restaurant_id`  | integer  | not null, indexed, foreign key      
`note`   | text   | not null        
`created_at`    | datetime    | not null 
`updated_at`    | datetime    | not null  

* `has_many spots`
* `has_many hotels`
* `has_many restaurants`