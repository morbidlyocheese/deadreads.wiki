## Database Schema

Schema for PostgreSQL using Sequelize ORM.

### Users
column name | data type | details
------------|-----------|--------
id | integer | not null, primary key
username | string | not null, indexed, unique
email | string | not null, indexed, unique
hashedPassword | string | not null
createdAt | datetime | not null
updatedAt | datetime | not null

- unique index on ```username```
- unique index on ```email```
- Sequelize ```hasMany``` ```Shelves``` association
- Sequelize ```hasMany``` ```Reviews``` association