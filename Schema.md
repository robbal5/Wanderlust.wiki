# Postgres Database Schema

## Users
| Column name       | Data type   | Details
| -----------       | ----------- | -------
| `id`              | Integer     | not null, primary key
| `email`           | String      | not null, indexed, unique
| `password_digest` | String      | not null
| `session_token`   | String      | not null, indexed, unique
| `name`            | String      | not null, indexed
| `phone_number`    | Integer     | not null, unique
| `date_of_birth`   | Date        | not null
| `address_id`      | Integer     | not null, indexed
| `profile_picture` | String      |
| `created_at`      | Datetime    | not null
| `updated_at`      | Datetime    | not null

* index on `email, unique: true`
* index on `session_token, unique: true`
* index on `name`
* index on `address_id`

## Properties
| Column name          | Data type   | Details
| -----------          | ----------- | -------
| `id`                 | Integer     | not null, primary key
| `address_id`         | String      | not null, indexed
| `user_id`            | Integer     | not null, indexed
| `name`               | String      | not null
| `description`        | Text        | not null
| `number_of_guests`   | Integer     | not null
| `number_of_bedrooms` | Integer     | not null
| `number_of_beds`     | Integer     | not null
| `number_of_baths`    | Integer     | not null
| `entire_home`        | Boolean     | not null
| `enhanced_clean`     | Boolean     | not null
| `self_check_in`      | Boolean     | not null
| `price`              | Integer     | not null
| `created_at`         | Datetime    | not null
| `updated_at`         | Datetime    | not null

* index on `address_id`
* index on `user_id`
* `address_id` references `addresses`
* `user_id` references `users`

## Amenities
| Column name   | Data type   | Details
| -----------   | ----------- | -------
| `id`          | Integer     | not null, primary key
| `name`        | String      | not null, inclusion specified
| `icon_url`    | String      | 

* preset list of amenities for properties to select from, inclusion validation on the name

## Property Amenities
| Column name   | Data type   | Details
| -----------   | ----------- | -------
| `id`          | Integer     | not null, primary key
| `property_id` | Integer     | not null
| `amenity_id`  | Integer     | not null

* Joins table for Properties and Amenities

## Reservations
| Column name   | Data type   | Details
| -----------   | ----------- | -------
| `id`          | Integer     | not null, primary key
| `property_id` | Integer     | not null, indexed
| `user_id`     | Integer     | not null, indexed
| `start_date`  | Date        | not null
| `end_date`    | Date        | not null
| `created_at`  | Datetime    | not null
| `updated_at`  | Datetime    | not null

* index on `property_id`
* index on `user_id`
* validation on `unique: [property_id, date range]`
* `property_id` references `properties`

## Cities
| Column name    | Data type   | Details
| -----------    | ----------- | -------
| `id`           | Integer     | not null, primary key
| `name`         | String      | not null, unique
| `state_id`     | Integer     | not null, indexed
| `created_at`   | Datetime    | not null
| `updated_at`   | Datetime    | not null

* index on `state_id`
* unique `name`
* `state_id` references `states`

## States
| Column name    | Data type   | Details
| -----------    | ----------- | -------
| `id`           | Integer | not null, primary key
| `name`         | String  | not null, unique
| `created_at`   | Datetime| not null
| `updated_at`   | Datetime| not null

* unique `name`

## Addresses
| Column name     | Data type   | Details
| -----------     | ----------- | -------
| `id`            | Integer     | not null, primary key
| `state_id`      | Integer     | not null, indexed
| `city_id`       | Integer     | not null, indexed
| `street_address`| String      | not null
| `zip_code`      | Integer     | not null
| `latitude`      | Float       | not null
| `longitude`     | Float       | not null
| `created_at`    | Datetime    | not null
| `updated_at`    | Datetime    | not null

* index on `state_id`
* index on `city_id``
* `state_id` references `states`
* `city_id` references `cities`

## Photos
| Column name       | Data type   | Details
| -----------       | ----------- | -------
| `id`              | Integer     | not null, primary key
| `property_id`     | Integer     | not null, indexed
| `url`             | String      | not null
| `profile_picture` | Boolean     | not null
| `created_at`      | Datetime    | not null
| `updated_at`      | Datetime    | not null

* index on `property_id`
* `property_id` references `properties`

## Reviews
| Column name    | Data type   | Details
| -----------    | ----------- | -------
| `id`           | Integer     | not null, primary key
| `property_id`  | Integer     | not null, indexed
| `user_id`      | Integer     | not null, indexed
| `review`       | Text        | not null
| `rating`       | Integer     | not null
| `created_at`   | Datetime    | not null
| `updated_at`   | Datetime    | not null

* index on `property_id`
* index on `user_id`
* `property_id` references `properties`
* `user_id` references `users`




