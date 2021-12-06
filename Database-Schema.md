![Data base ](https://github.com/droid97/solo-project/blob/main/authenticate-me/frontend/images/databseschema.drawio%20(3).png)
Users
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| username      | string        | not null, unique          |
| email         | string        | not null, unique          |
| hashedPassword| string.binary | not null                  |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |


Bookings
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| propertiesId  | string        | not null, unique          |
| userId        | string        | not null, unique |
| Arriving      | string.binary | not null                  |
| Departing     | string.binary | not null                  |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |

Properties
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| userId        | integer       | not null, PK              |
| name          | varchar       | not null, unique          |
| address       | varchar       | not null                  |
| city          | varchar       | not null                  |
| state         | varchar       | not null                  |
| country       | varchar       | not null                  |
| price         | decimal       | not null                  |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |

Images
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| propertyId    | varchar       | not null, unique          |
| urls          | varchar       | not null                  |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |