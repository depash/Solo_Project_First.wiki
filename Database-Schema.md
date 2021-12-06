Users
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| username      | string        | not null, unique          |
| email         | string        | not null, indexed, unique |
| hashedPassword| string.binary | not null                  |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |

Albums
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| title         | string        | not null                  |
| description   | text          | not null                  |
| userId        | integer       | not null, FK              |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |

pictures
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| picture       | string        | not null                  |
| userId        | integer       | not null FK               |
| albumId       | integer       | not null  FK              |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |
* `AlbumId` references `album` table