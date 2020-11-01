## Database Schema

Schema for PostgreSQL using Sequelize ORM.

### Users
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
username | string | not null, indexed, unique
email | string | not null, indexed, unique
hashedPassword | string | not null
cryptsId | integer | not null, fk Crypts.id
birthdate | date | not null
fullName | string | not null
gender | string | not null
createdAt | datetime | not null
updatedAt | datetime | not null

- unique index on ```username```
- unique index on ```email```
- Sequelize ```hasMany``` ```Bookcrypts``` association
- Sequelize ```hasMany``` ```Reviews``` association

### Victims
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
userId | int | fk Users.id
following | string | fk Users.username

- ```userId``` references ```Users``` table
- ```following``` references ```Users``` table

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

### Crypts
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
name | string | 
userId | integer | not null, fk Users.id

- ```userId``` references ```Users``` table
- Sequelize ```belongsTo``` ```Users``` table

### Tags
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
name | string |
userId | int | not null, fk Users.id

- Sequelize ```belongsToMany``` ```Books``` table
 - ```userId``` references ```Users``` table

### Reviews
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
review | text | 
userId | integer | not null, fk User.id

- ```userId``` references ```Users``` table
- Sequelize ```belongsTo``` ```ReviewsJoinsBooks``` table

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