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

<mark>Marked text</mark>