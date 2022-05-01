![DIYnote_db_schema](https://user-images.githubusercontent.com/94598069/166122402-eb923857-0ae3-4364-8dcc-9ef0487a2362.jpg)

## `users table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| username      | string(4, 30) | unique, not null |
| email         | string(3, 256)| unique, not null |
| hashedPassword| string.binary | unique, not null |
- A user has many notes
- A user has many notebooks
- A user has many tags

## `notebooks table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| name          | string | not null |
| userId        | integer| foreign key, not null |
* `userId` references `users` table
- Many notebooks belong to a user
- A notebook has many notes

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
- Many notes belong to a user
- Many notes belong to a notebook 
- A note has many note_tags
- Many notes belong to many tags through note_tags table

## `tags table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| name          | string | not null, unique |
| userId        | integer| foreign key, not null |
* `userId` references `users` table
- Many tags belong to a user 
- A tag has many note_tags
- Many tags belong to many notes through note_tags table

## `note_tags table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| noteId        | integer | foreign key, not null |
| tagId         | integer | foreign key, not null |
* `noteId` references `notes` table
* `tagId` references `tags` table
- A join table for notes and tags
