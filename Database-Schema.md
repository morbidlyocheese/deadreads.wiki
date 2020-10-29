## Database Schema

Schema for PostgreSQL using Sequelize ORM.

### Users
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
username | string | not null, indexed, unique
email | string | not null, indexed, unique
hashedPassword | string | not null
readId | integer | not null, fk Read
wantToReadId | integer | not null, fk WantToRead
createdAt | datetime | not null
updatedAt | datetime | not null

- unique index on ```username```
- unique index on ```email```
- Sequelize ```hasMany``` ```Shelves``` association
- Sequelize ```hasMany``` ```Reviews``` association

### Books
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
author | string | not null
title | string | not null
publisher | string | not null
publication date | string | not null
tags | string | fk Tags.id

- ```tags``` references ```Tags``` table
- Sequelize ```hasMany``` ```Tags``` table
- Sequelize ```hasMany``` ```Reviews``` table

### Bookshelves
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
name | string | 
userId | integer | not null, fk Users.id

- ```userId``` references ```Users``` table

### Tags
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
name | string |

- Sequelize ```belongsToMany``` ```Books``` table

### Reviews
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
review | text | 
userId | integer | not null, fk User.id

- ```userId``` references ```Users``` table
- Sequelize ```belongsToMany``` ```Books``` table

### ReviewsJoinsBooks
column name | data type | details
------------|-----------|--------
reviewId | integer | fk Reviews.id
bookId | integer | fk Books.id

- ```reviewId``` references ```Reviews``` table
- ```bookId``` references ```Books``` table

### UsersJoinsBooks
column name | data type | details
------------|-----------|--------
bookId | integer | fk Books.id
userId | integer | fk Users.id

- ```userId``` references ```Users``` table
- ```bookId``` references ```Books``` table