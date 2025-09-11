This project uses expanded Apache Guacamole's PostgreSQL Database.
_to be elaborated on_

# Deployed tables

---

### administrators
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

---

### clients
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

---

### roles
| Field       | Type        | Constraints   | Default     |
| :---------- | :---------- | :------------ | :---------- |
| uuid        | UUID        | PRIMARY KEY   | RANDOM UUID |
| name        | VARCHAR(50) | UNIQUE        | -           |
| permissions | INT         | -             | 0           |

---

### groups
| Field | Type        | Constraints | Default     |
| :---- | :---------- | :---------- | :---------- |
| uuid  | UUID        | PRIMARY KEY | RANDOM UUID |
| name  | VARCHAR(50) | UNIQUE      | -           |

---

### administrators_roles
| Field              | Type | Constraints                                     | Default |
| :----------------- | :--- | :---------------------------------------------- | :------ |
| administrator_uuid | UUID | PRIMARY KEY, FOREIGN KEY → administrators(uuid) | -       |
| role_uuid          | UUID | PRIMARY KEY, FOREIGN KEY → roles(uuid)          | -       |

---

### clients_groups
| Field       | Type | Constraints                                 | Default |
| :---------- | :--- | :------------------------------------------ | :------ |
| client_uuid | UUID | PRIMARY, FOREIGN KEY → clients(uuid)        | -       |
| group_uuid  | UUID | PRIMARY, FOREIGN KEY → groups(uuid)         | -       |

---

### deployed_machines_owners
| Field       | Type | Constraints                                | Default |
| :---------- | :--- | :----------------------------------------- | :------ |
| machine_uuid| UUID | PRIMARY KEY                                | -       |
| owner_uuid  | UUID | FOREIGN KEY → administrators(uuid)         | -       |

---

### deployed_machines_clients
| Field       | Type | Constraints                              | Default |
| :---------- | :--- | :--------------------------------------- | :------ |
| machine_uuid| UUID | PRIMARY KEY                              | -       |
| client_uuid | UUID | PRIMARY KEY, FOREIGN KEY → clients(uuid) | -       |

---

### network_panel_states
| Field      | Type  | Constraints                                     | Default |
| :--------- | :---- | :---------------------------------------------- | :------ |
| owner_uuid | UUID  | PRIMARY KEY, FOREIGN KEY → administrators(uuid) | -       |
| positions  | JSONB | NOT NULL                                        | -       |

---

### network_snapshots
| Field      | Type        | Constraints                                | Default           |
| :--------- | :---------- | :----------------------------------------- | :---------------- |
| uuid       | UUID        | PRIMARY KEY                                | RANDOM UUID       |
| owner_uuid | UUID        | FOREIGN KEY → administrators(uuid)         | -                 |
| name       | VARCHAR(24) | UNIQUE NOT NULL                            | -                 |
| created_at | TIMESTAMP   | NOT NULL                                   | CURRENT TIMESTAMP |
| intnets    | JSONB       | NOT NULL                                   | -                 |
| positions  | JSONB       | NOT NULL                                   | -                 |

---

### machine_snapshots
| Field      | Type        | Constraints                                | Default           |
| :--------- | :---------- | :----------------------------------------- | :---------------- |
| uuid       | UUID        | PRIMARY KEY                                | RANDOM UUID       |
| owner_uuid | UUID        | FOREIGN KEY → administrators(uuid)         | -                 |
| name       | VARCHAR(24) | UNIQUE NOT NULL                            | -                 |
| created_at | TIMESTAMP   | NOT NULL                                   | CURRENT TIMESTAMP |
| size       | BIGINT      | -                                          | 0                 |

---

### shared_machine_snapshots
| Field         | Type | Constraints                                | Default |
| :------------ | :--- | :----------------------------------------- | :------ |
| snapshot_uuid | UUID | PRIMARY KEY, FOREIGN KEY → machine_snapshots(uuid)      | -       |
| recipient_uuid| UUID | PRIMARY KEY, FOREIGN KEY → administrators(uuid)         | -       |

