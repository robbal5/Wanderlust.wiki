# Postgres Database Schema

## Users
| Column name | Data type   | Details
| ----------- | ----------- | -------
| id              | Integer | not null, primary key
| email           | String  | not null, indexed, unique
| password_digest | String  | not null
| session_token   | String  | not null, indexed, unique
| phone_number    | Integer | not null, unique
| date_of_birth   | Date    | not null
| gender          | String  | not null, inclusion in [Male, Female, Other]
| address_id      | Integer | not null, indexed
| created_at      | Datetime| not null
| updated_at      | Datetime| not null

## Properties
| Column name | Data type   | Details
| ----------- | ----------- | -------
| id              | Integer | not null, primary key
| name           | String  | not null, indexed, unique
| address_id | String  | not null
|   | String  | not null, indexed, unique
| phone_number    | Integer | not null, unique
| date_of_birth   | Date    | not null
| gender          | String  | not null, inclusion in [Male, Female, Other]
| address_id      | Integer | not null, indexed
| created_at      | Datetime| not null
| updated_at      | Datetime| not null

## Reservations

## Cities
| Column name | Data type   | Details
| ----------- | ----------- | -------
| id           | Integer | not null, primary key
| name         | String  | not null, unique
| state_id     | Integer | not null, indexed
| created_at   | Datetime| not null
| updated_at   | Datetime| not null

## States
| Column name | Data type   | Details
| ----------- | ----------- | -------
| id           | Integer | not null, primary key
| name         | String  | not null, unique
| country_id     | Integer | not null, indexed
| created_at   | Datetime| not null
| updated_at   | Datetime| not null

## Countries
| Column name | Data type   | Details
| ----------- | ----------- | -------
| id           | Integer | not null, primary key
| name         | String  | not null, unique
| created_at   | Datetime| not null
| updated_at   | Datetime| not null

## Addresses

## Photos

## Reviews





