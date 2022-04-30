# Postgres Database Schema


## `users table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| username      | string(4, 30) | unique, not null |
| email         | string(3, 256)| unique, not null |
| hashedPassword| string.binary | unique, not null |

## `notes table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| title         | string |  |
| content       | text | not null |
| userId        | integer| foreign key, not null |
| notebooksId    | integer | foreign key, not null |
* `userId` references `users` table
* `notebooksId` references `notebooks table`

