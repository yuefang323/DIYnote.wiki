# Postgres Database Schema
![DIYnote_db_schema](https://user-images.githubusercontent.com/94598069/166122402-eb923857-0ae3-4364-8dcc-9ef0487a2362.jpg)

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
| notebookId   | integer | foreign key, not null |
| userId        | integer| foreign key, not null |
* `notebookId` references `notebooks table`
* `userId` references `users` table

## `notebooks table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| name          | string |  |
| userId        | integer| foreign key, not null |
* `userId` references `users` table

## `tags table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| name          | string | not null |
| userId        | integer| foreign key, not null |
* `userId` references `users` table

## `note_tags table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| noteId        | integer | foreign key, not null |
| tagId         | integer | foreign key, not null |
* `noteId` references `notes` table
* `tagId` references `tags` table
