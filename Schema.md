## Users

column name     | data type | details
----------------|-----------|----------
id              | integer   | not null
email           | string    | not null, unique
f_name          | string    | not null
l_name          | string    | not null
session_token   | string    | not null
password_digest | string    | not null

+ Index on `:email`

## Item

column name     | data type | details
----------------|-----------|----------
id              | integer   | not null
user_id         | integer   | not null
name            | string    | not null
description     | string    | not null
purchase        | float     | not null
asking          | float     | not null
sold            | float     | default 0
sites           | text      | array, default []

+ Index on `:name`
+ `user_id` is a reference to the user table