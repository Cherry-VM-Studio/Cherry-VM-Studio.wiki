This project uses expanded Apache Guacamole's PostgreSQL Database.
_to be elaborated on_

# Deployed tables

### administrators
_This table contains data of the administrative users._
| Field         | Type        | Constraints                  | Default          |
| :------------ | :---------- | :--------------------------- | :--------------- |
| uuid          | UUID        | PRIMARY KEY                  | RANDOM UUID      |
| username      | VARCHAR(24) | UNIQUE NOT NULL              | -                |
| password      | VARCHAR(60) | NOT NULL                     | -                |
| name          | VARCHAR(50) | -                            | -                |
| surname       | VARCHAR(50) | -                            | -                |
| email         | VARCHAR(255)| UNIQUE                       | -                |
| creation_date | DATE        | NOT NULL                     | CURRENT DATE     |
| last_active   | TIMESTAMP   | -                            | -                |
| disabled      | BOOLEAN     | -                            | FALSE            |


### clients
_This table contains data of the client users._
| Field         | Type        | Constraints                  | Default          |
| :------------ | :---------- | :--------------------------- | :--------------- |
| uuid          | UUID        | PRIMARY KEY                  | RANDOM UUID      |
| username      | VARCHAR(24) | UNIQUE NOT NULL              | -                |
| password      | VARCHAR(60) | NOT NULL                     | -                |
| name          | VARCHAR(50) | -                            | -                |
| surname       | VARCHAR(50) | -                            | -                |
| email         | VARCHAR(255)| UNIQUE                       | -                |
| creation_date | DATE        | NOT NULL                     | CURRENT DATE     |
| last_active   | TIMESTAMP   | -                            | -                |
| disabled      | BOOLEAN     | -                            | FALSE            |



### roles
_This table contains data of administrative roles deployed in the application and the permissions they grant._
| Field       | Type        | Constraints   | Default     |
| :---------- | :---------- | :------------ | :---------- |
| uuid        | UUID        | PRIMARY KEY   | RANDOM UUID |
| name        | VARCHAR(50) | UNIQUE        | -           |
| permissions | INT         | -             | 0           |



### groups
_This table contains data of groups of client users._
| Field | Type        | Constraints | Default     |
| :---- | :---------- | :---------- | :---------- |
| uuid  | UUID        | PRIMARY KEY | RANDOM UUID |
| name  | VARCHAR(50) | UNIQUE      | -           |



### administrators_roles
_This table links the administrators to the roles they are granted with._
| Field              | Type | Constraints                                     | Default |
| :----------------- | :--- | :---------------------------------------------- | :------ |
| administrator_uuid | UUID | PRIMARY KEY, FOREIGN KEY → administrators(uuid) | -       |
| role_uuid          | UUID | PRIMARY KEY, FOREIGN KEY → roles(uuid)          | -       |



### clients_groups
_This table matches the clients with the groups they belong to._
| Field       | Type | Constraints                                 | Default |
| :---------- | :--- | :------------------------------------------ | :------ |
| client_uuid | UUID | PRIMARY, FOREIGN KEY → clients(uuid)        | -       |
| group_uuid  | UUID | PRIMARY, FOREIGN KEY → groups(uuid)         | -       |



### deployed_machines_owners
_This table links the machines with their owners (administrative accounts)._
| Field       | Type | Constraints                                | Default |
| :---------- | :--- | :----------------------------------------- | :------ |
| machine_uuid| UUID | PRIMARY KEY                                | -       |
| owner_uuid  | UUID | FOREIGN KEY → administrators(uuid)         | -       |



### deployed_machines_clients
_This table links the clients with the machines they were assigned to by the machines' owners._
| Field       | Type | Constraints                              | Default |
| :---------- | :--- | :--------------------------------------- | :------ |
| machine_uuid| UUID | PRIMARY KEY                              | -       |
| client_uuid | UUID | PRIMARY KEY, FOREIGN KEY → clients(uuid) | -       |



### network_panel_states
_This table stores the node positions within the network panel, enabling users to reopen the panel and restore their customized layout._
| Field      | Type  | Constraints                                     | Default |
| :--------- | :---- | :---------------------------------------------- | :------ |
| owner_uuid | UUID  | PRIMARY KEY, FOREIGN KEY → administrators(uuid) | -       |
| positions  | JSONB | NOT NULL                                        | -       |



### network_snapshots
_This table contains saved snapshots of the network panel._
- _`positions` field is responsible for saving the positions of nodes in the network panel_
- _`intnets` saves the actual machine - intnet connections_

| Field      | Type        | Constraints                                | Default           |
| :--------- | :---------- | :----------------------------------------- | :---------------- |
| uuid       | UUID        | PRIMARY KEY                                | RANDOM UUID       |
| owner_uuid | UUID        | FOREIGN KEY → administrators(uuid)         | -                 |
| name       | VARCHAR(24) | UNIQUE NOT NULL                            | -                 |
| created_at | TIMESTAMP   | NOT NULL                                   | CURRENT TIMESTAMP |
| intnets    | JSONB       | NOT NULL                                   | -                 |
| positions  | JSONB       | NOT NULL                                   | -                 |



### machine_snapshots
_This table contains saved machine snapshots. These snapshots can be later used during creation of the new virtual machines._
| Field      | Type        | Constraints                                | Default           |
| :--------- | :---------- | :----------------------------------------- | :---------------- |
| uuid       | UUID        | PRIMARY KEY                                | RANDOM UUID       |
| owner_uuid | UUID        | FOREIGN KEY → administrators(uuid)         | -                 |
| name       | VARCHAR(24) | UNIQUE NOT NULL                            | -                 |
| created_at | TIMESTAMP   | NOT NULL                                   | CURRENT TIMESTAMP |
| size       | BIGINT      | -                                          | 0                 |



### shared_machine_snapshots
_This table links saved machine snapshots to the administrators they are shared with._
| Field         | Type | Constraints                                | Default |
| :------------ | :--- | :----------------------------------------- | :------ |
| snapshot_uuid | UUID | PRIMARY KEY, FOREIGN KEY → machine_snapshots(uuid)      | -       |
| recipient_uuid| UUID | PRIMARY KEY, FOREIGN KEY → administrators(uuid)         | -       |

