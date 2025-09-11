This project uses expanded Apache Guacamole's PostgreSQL Database.
_to be elaborated on_

# Tables

### administrators
| Field     | Type        | Constraints     | Default |
| :-------- | :---------- | :-------------- | :-----: |
| uuid      | UUID        | PRIMARY KEY     | random UUID |
| username  | VARCHAR(24) | UNIQUE NOT NULL | - |
| password  | VARCHAR(60) | NOT NULL        | - |
| name      | VARCHAR(50) | - | - |
| surname   | VARCHAR(50) | - | - |
| email     | VARCHAR(255)| UNIQUE          | - |
| creation_date | DATE    | NOT NULL        | current date | - |
| last_active | TIMESTAMP | - | - |
| disabled  | BOOLEAN     | - | FALSE |
