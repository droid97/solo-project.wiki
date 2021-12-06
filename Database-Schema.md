Users
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| username      | string        | not null, unique          |
| email         | string        | not null, indexed, unique |
| hashedPassword| string.binary | not null                  |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |


Bookings
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| homeId        | string        | not null, unique          |
| email         | string        | not null, indexed, unique |
| hashedPassword| string.binary | not null                  |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |