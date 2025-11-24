Cherry API is a core component of the CVMS Stack, serving as an intermediate layer that bridges the frontend with low-level backend solutions. It provides the web application with HTML and WebSocket endpoints, enabling secure and streamlined data transfer.
<br/><br/>

# Table of Contents

-   [Technologies used](#Technologies)
-   [Structure](#Structure)
-   [Documentation](#Documentation)
    -   [Endpoints Module](#endpoints-module)
    -   [Users Module](#Users-Module)
        -   [Models](#models)
        -   [Functions](#functions)
    -   [Authentication Module](#Authentication-Module)
        -   [Models](#models-1)
        -   [Functions](#functions-1)
        -   [Dependency Annotations](#dependency-annotations)
    -   [Postgresql Module](#postgresql-module)
        -   [Models](#models-2)
        -   [Functions](#functions-2)
        -   [Service Classes](#service-classes)
    -   [Machines Module](#machines-module)
        -   [Models](#models-3)
        -   [Functions](#functions-3)
    -   [WebSocket Module](#websocket-module)
        -   [Models](#models-4)
        -   [Service Classes](#service-classes-1)
            <br/><br/>

# Technologies

Cherry API is primarily built using functional Python, with certain modules following an object-oriented approach. Pydantic is used for defining data models and documenting variable types.<br/><br/>
The core of the API is built upon the FastAPI Library. Its other main dependencies include, but are not limited to:

-   Libvirt Virtualization API - enabling direct interaction with virtual machines.
-   Psycopg - responsible for connecting with the [CVMS' PostgreSQL Database](PostgreSQL-Database).
    <br/><br/>

# Structure

<img width="400" alt="Modules hierarchy diagram" align="right" src="https://github.com/user-attachments/assets/0e33f6ee-bd10-4629-adbf-d50e5cca37a5" />

Cherry API structure's major principle is the seperation of modules. The FastAPI app object only directly references the top-level modules, which include:

-   the `endpoints` module - defining the App's endpoints.
-   the `exceptions` module - modifying the App's exception handlers.

These top-level modules reference lower-level modules as presented in the graphic.<br/><br/>
⚠ **To maintain code clarity as the API grows, modules of the same hierarchy must not reference each other.**

> **E.g.:** functions in the `users` module should not verify whether a user is logged in, as this responsibility belongs to the `authentication` module. Such checks should instead be performed at a higher level.

> **Exception:** It is permitted to import class models from the same or higher-level modules in the hierarchy.

### Creating new modules

**Each module is required to:**

1. Include the `__init__.py` file.
2. Export all submodules by default.
3. Follow the naming conventions for the included files:
    - `models.py` – contains all module-specific data models
4. Be placed in the `/api/application/` directory within the `/API` project.

**Notes:**

-   Modules can include submodules to improve code organization.
-   It is recommended that the `__init__.py` file contains only exports, for example:

```py
from .constants import *
from .functions import *
from .models import *
```

### Using modules

It is recommended to avoid importing entire modules to prevent circular import issues.
<br/><br/>

# Documentation

<details open>
<summary>

## Endpoints Module
_This module initiates endpoints in the application on import. It's directly referenced in the application's initialization module._ 

</summary>

Documentation regarding application's endpoints is automatically provided by the FastAPI's swagger at `<domain>/api/docs`. 

</details>

<details open>
<summary>

## Users Module

_This module is responsible for retrieving and managing user data._

</summary>

<details open>
<summary>

### Models

</summary>

#### `AccountTypes`

Represents possible account types in the system.

**Type:** `Literal`

**Values:**

-   `"administrative"` – Administrative account.
-   `"client"` – Client account.

---

#### `GroupInDB`

Represents a group stored in the database.

**Type:** `Pydantic Model`

**Fields:**

-   `uuid: UUID` – Unique identifier of the group.
-   `name: str` – Name of the group.

---

#### `RoleInDB`

Represents a role stored in the database.

**Type:** `Pydantic Model`

**Fields:**

-   `uuid: UUID` – Unique identifier of the role.
-   `name: str` – Name of the role.
-   `permissions: int` – Permission level (bitmask or numeric value).

---

#### `AdministratorInDB`

Represents an administrator account stored in the database.

**Type:** `Pydantic Model`

**Fields:**

-   `uuid: UUID` – Unique identifier of the administrator.
-   `password: str` – Hashed password.
-   `username: str` – Username of the administrator.
-   `email: str | None` – Optional email address.
-   `name: str | None` – Optional first name.
-   `surname: str | None` – Optional surname.
-   `creation_date: date` – Date of account creation. Defaults to today.
-   `last_active: datetime | None` – Last login timestamp.
-   `disabled: bool` – Whether the account is disabled. Defaults to `False`.

---

#### `ClientInDB`

Represents a client account stored in the database.

**Type:** `Pydantic Model`

**Fields:**

-   `uuid: UUID` – Unique identifier of the client.
-   `password: str` – Hashed password.
-   `username: str` – Username of the client.
-   `email: str | None` – Optional email address.
-   `name: str | None` – Optional first name.
-   `surname: str | None` – Optional surname.
-   `creation_date: date` – Date of account creation. Defaults to today.
-   `last_active: datetime | None` – Last login timestamp.
-   `disabled: bool` – Whether the account is disabled. Defaults to `False`.

---

#### `AdministratorsRoles`

Represents the database relation between administrators and their roles.

**Type:** `Pydantic Model`

**Fields:**

-   `administrator_uuid: UUID` – Identifier of the administrator.
-   `role_uuid: UUID` – Identifier of the role.

---

#### `ClientsGroups`

Represents the database relation between clients and their groups.

**Type:** `Pydantic Model`

**Fields:**

-   `client_uuid: UUID` – Identifier of the client.
-   `group_uuid: UUID` – Identifier of the group.

---

#### `AnyUserInDB`

Represents any user type stored in the database.

**Type:** `Union`

**Possible Values:**

-   `AdministratorInDB` [<sub>(ref)&nbsp;</sub>](#administratorindb)
-   `ClientInDB` [<sub>(ref)&nbsp;</sub>](#clientindb)

---

#### `Group`

API response model extending `GroupInDB` [<sub>(ref)&nbsp;</sub>](#groupindb) with associated users.

**Type:** `Pydantic Model`

**Fields:**

-   `uuid: UUID` – Group ID.
-   `name: str` – Group name.
-   `users: list[ClientInDB]` [<sub>(ref)&nbsp;</sub>](#clientindb) – Users in the group.

---

#### `Role`

API response model extending `RoleInDB` [<sub>(ref)&nbsp;</sub>](#roleindb) with associated administrators.

**Type:** `Pydantic Model`

**Fields:**

-   `uuid: UUID` – Role ID.
-   `name: str` – Role name.
-   `permissions: int` – Permission level.
-   `users: list[AdministratorInDB]` [<sub>(ref)&nbsp;</sub>](#administratorindb) – Administrators with this role.

---

#### `Administrator`

API response model extending `AdministratorInDB` [<sub>(ref)&nbsp;</sub>](#administratorindb) with additional fields for account type, roles, and permissions.

**Type:** `Pydantic Model`

**Fields:**

-   `uuid: UUID` – Unique identifier of the administrator.
-   `password: str` – Hashed password.
-   `username: str` – Username of the administrator.
-   `email: str | None` – Optional email address.
-   `name: str | None` – Optional first name.
-   `surname: str | None` – Optional surname.
-   `creation_date: date` – Date of account creation. Defaults to today.
-   `last_active: datetime | None` – Last login timestamp.
-   `disabled: bool` – Whether the account is disabled. Defaults to `False`.
-   `account_type: Literal["administrative"]` – Always `"administrative"`.
-   `roles: list[RoleInDB]` [<sub>(ref)&nbsp;</sub>](#roleindb) – Roles assigned to the administrator.
-   `permissions: int` – Permission level.

---

#### `Client`

API response model extending `ClientInDB` [<sub>(ref)&nbsp;</sub>](#clientindb) with account type and groups.

**Type:** `Pydantic Model`

**Fields:**

-   `uuid: UUID` – Unique identifier of the client.
-   `password: str` – Hashed password.
-   `username: str` – Username of the client.
-   `email: str | None` – Optional email address.
-   `name: str | None` – Optional first name.
-   `surname: str | None` – Optional surname.
-   `creation_date: date` – Date of account creation. Defaults to today.
-   `last_active: datetime | None` – Last login timestamp.
-   `disabled: bool` – Whether the account is disabled. Defaults to `False`.
-   `account_type: Literal["client"]` – Always `"client"`.
-   `groups: list[GroupInDB]` [<sub>(ref)&nbsp;</sub>](#groupindb) – Groups the client belongs to.

---

#### `AnyUser`

Represents any user type in API responses.

**Type:** `Union`

**Possible Values:**

-   `Administrator` [<sub>(ref)&nbsp;</sub>](#administrator)
-   `Client` [<sub>(ref)&nbsp;</sub>](#client)

---

#### `CreateGroupForm`

Request model for creating a new group. Extends `Group` [<sub>(ref)&nbsp;</sub>](#group) and auto-generates a UUID on initialization.

**Type:** `Pydantic Model`

**Fields:**

-   `uuid: UUID | None` – Auto-generated UUID even if one was provided.
-   `name: str` – Group name.
-   `users: list[UUID]` – UUIDs of users in the group.

---

#### `CreateAdministratorForm`

Request model for creating a new administrator. Extends `Administrator` [<sub>(ref)&nbsp;</sub>](#administrator) and auto-generates a UUID on initialization.

**Type:** `Pydantic Model`

**Fields:**

-   `uuid: UUID | None` – Auto-generated UUID even if one was provided.
-   `username: str` – Username of the administrator.
-   `password: str` – Hashed password.
-   `email: str | None` – Optional email address.
-   `name: str | None` – Optional first name.
-   `surname: str | None` – Optional surname.
-   `creation_date: date` – Date of account creation. Defaults to today.
-   `last_active: datetime | None` – Last login timestamp.
-   `disabled: bool` – Whether the account is disabled. Defaults to `False`.
-   `roles: list[UUID]` – UUIDs of assigned roles.

---

#### `CreateClientForm`

Request model for creating a new client. Extends `Client` [<sub>(ref)&nbsp;</sub>](#client) and auto-generates a UUID on initialization.

**Type:** `Pydantic Model`

**Fields:**

-   `uuid: UUID | None` – Auto-generated UUID even if one was provided.
-   `username: str` – Username of the client.
-   `password: str` – Hashed password.
-   `email: str | None` – Optional email address.
-   `name: str | None` – Optional first name.
-   `surname: str | None` – Optional surname.
-   `creation_date: date` – Date of account creation. Defaults to today.
-   `last_active: datetime | None` – Last login timestamp.
-   `disabled: bool` – Whether the account is disabled. Defaults to `False`.
-   `groups: list[UUID]` – UUIDs of assigned groups.
-   Other inherited fields from `Client` [<sub>(ref)&nbsp;</sub>](#client).

---

#### `CreateUserForm`

Represents any valid form for creating a user.

**Type:** `Union`

**Possible Values:**

-   `CreateAdministratorForm` [<sub>(ref)&nbsp;</sub>](#createadministratorform)
-   `CreateClientForm` [<sub>(ref)&nbsp;</sub>](#createclientform)

---

#### `ModifyUserForm`

Request model for modifying user details.

**Type:** `Pydantic Model`

**Fields:**

-   `username: str | None` – New username.
-   `email: str | None` – New email.
-   `name: str | None` – New first name.
-   `surname: str | None` – New surname.
-   `roles: list[UUID] | None` – New roles for administrator users.
-   `groups: list[UUID] | None` – New groups for client users.

---

#### `Filters`

Represents filter parameters for querying users.

**Type:** `Pydantic Model`

**Fields:**

-   `account_type: AccountTypes` [<sub>(ref)&nbsp;</sub>](#accounttypes) `| None` – Filter by account type.
-   `group: UUID | None` – Filter by group ID.
-   `role: UUID | None` – Filter by role ID.

---

</details>

</summary>

<details open>
<summary>

### Functions

</summary>

#### `is_admin`

Checks whether a given user has an administrator account type. Acts as a type guard: True indicates `user` is an Administrator [<sub>ref</sub>](#administrator).

**Arguments:**

-   `user: AnyUser` [<sub>ref</sub>](#anyuser) – The user object to check.

**Returns:**

-   `bool` – `True` if the user is an administrator, otherwise `False`.

---

#### `is_client`

Checks whether a given user has a client account type. Acts as a type guard: True indicates `user` is a Client [<sub>ref</sub>](#client).


**Arguments:**

-   `user: AnyUser` [<sub>ref</sub>](#anyuser) – The user object to check.

**Returns:**

-   `bool` – `True` if the user is a client, otherwise `False`.

---

#### `has_permissions`

Determines whether a user has all permissions specified by a given mask. Uses bitwise OR to validate against the user’s permissions. It is recommended to use the `verify_permissions` [<sub>ref</sub>](#verify_permissions) function instead, unless you need to implement custom behavior for missing permissions.

**Arguments:**

-   `user: AnyUser` [<sub>ref</sub>](#anyuser) – The user whose permissions are checked.
-   `mask: int = 0` – The permission mask to verify.

**Returns:**

-   `bool` – `True` if the user has all required permissions, otherwise `False`. Will **always** return `False` for client users, even when mask is 0.

---

#### `verify_permissions`

Validates that a user has the required permissions. Raises an exception if not.

**Arguments:**

-   `user: AnyUser` [<sub>ref</sub>](#anyuser) – The user to validate.
-   `mask: int = 0` – The required permission mask.

**Returns:**

-   `None`

**Raises:**

-   `HTTPException` – With status code `403` if the user lacks the required permissions. Will **always** raise this for client users, even when mask is 0.

---

#### `verify_can_manage_user`

Checks whether the current user has permission to manage another user. A user can always manage themselves. Managing other users requires elevated permissions depending on the target’s account type.

**Arguments:**

-   `current_user: AnyUser` [<sub>ref</sub>](#anyuser) – The user performing the action.
-   `modified_user: AnyUser` [<sub>ref</sub>](#anyuser) – The target user being managed.

**Returns:**

-   `None`

**Raises:**

-   `HTTPException` – With status code `403` if the current user lacks the required permissions.

---

#### `verify_can_change_password`

Checks whether the current user has permission to change another user’s password. A user can always change their own password. Changing other users’ passwords requires elevated permissions depending on the target’s account type.

**Arguments:**

-   `current_user: AnyUser` [<sub>ref</sub>](#anyuser) – The user performing the action.
-   `modified_user: AnyUser` [<sub>ref</sub>](#anyuser) – The target user whose password is being modified.

**Returns:**

-   `None`

**Raises:**

-   `HTTPException` – With status code `403` if the current user lacks the required permissions.

---

#### `verify_permission_integrity`

Ensures that the combined permissions of all assigned roles add up to the full permission set. This is used to verify the integrity of assigned roles against the system’s maximum possible permissions.

**Arguments:**

-   `assigned_roles: list[RoleInDB]` [<sub>ref</sub>](#roleindb) – A collection of roles assigned to the user.

**Returns:**

-   `bool` – `True` if the combined permissions cover all possible permissions, otherwise `False`.

---

#### `get_parent_table`

Returns the database table name (`administrators` or `clients`) corresponding to the given user’s account type.

**Arguments:**

-   `user: AnyUser` [<sub>ref</sub>](#anyuser) – The user object.

**Returns:**

-   `Literal['administrators', 'clients']` – The table name for the given user.

---

#### `get_administrators`

Fetches all administrators from the database, attaching their associated roles and computing permissions.

**Returns:**

-   `dict[UUID, Administrator]` [<sub>ref</sub>](#administrator) – A mapping of administrator UUIDs to administrator objects.

---

#### `get_clients`

Fetches all clients from the database, attaching their associated groups.

**Returns:**

-   `dict[UUID, Client]` [<sub>ref</sub>](#client) – A mapping of client UUIDs to client objects.

---

#### `get_all_users`

Fetches all users (administrators and clients) from the database.

**Returns:**

-   `dict[UUID, Administrator | Client]` – A combined mapping of all user UUIDs to their respective objects.

---

#### `get_administrator_by_field`

Retrieves an administrator from the database by a specific field and attaches their roles and permissions.

**Arguments:**

-   `field_name: Literal["uuid","username","email"]` – The name of the field to filter by.
-   `value: str` – The field value to match.

**Returns:**

-   `Administrator | None` [<sub>ref</sub>](#administrator) – The administrator object if found, otherwise `None`.

---

#### `get_client_by_field`

Retrieves a client from the database by a specific field and attaches their groups.

**Arguments:**

-   `field_name: Literal["uuid","username","email"]` – The name of the field to filter by.
-   `value: str` – The field value to match.

**Returns:**

-   `Client | None` [<sub>ref</sub>](#client) – The client object if found, otherwise `None`.

---

#### `get_user_by_field`

Retrieves any user (administrator or client) by a specific field.

**Arguments:**

-   `field_name: Literal["uuid","username","email"]` – The name of the field to filter by.
-   `value: str` – The field value to match.

**Returns:**

-   `AnyUser | None` [<sub>ref</sub>](#anyuser) – The user object if found, otherwise `None`.

---

#### `get_user_by_username`

Retrieves a user by their username.

**Arguments:**

-   `username: str` – The username to search for.

**Returns:**

-   `AnyUser | None` [<sub>ref</sub>](#anyuser) – The user object if found, otherwise `None`.

---

#### `get_user_by_email`

Retrieves a user by their email.

**Arguments:**

-   `email: str` – The email to search for.

**Returns:**

-   `AnyUser | None` [<sub>ref</sub>](#anyuser) – The user object if found, otherwise `None`.

---

#### `get_user_by_uuid`

Retrieves a user by their UUID.

**Arguments:**

-   `uuid: UUID` – The user’s unique identifier.

**Returns:**

-   `AnyUser | None` [<sub>ref</sub>](#anyuser) – The user object if found, otherwise `None`.

---

#### `get_filtered_users`

Fetches users (administrators and/or clients) filtered by role, group, or account type.

**Arguments:**

-   `filters: Filters` [<sub>ref</sub>](#filters) – Filter options for querying users.

**Returns:**

-   `dict[UUID, AnyUser]` [<sub>ref</sub>](#anyuser) – A mapping of UUIDs to users matching the filters.

---

#### `delete_user_by_uuid`

Deletes a user (administrator or client) by UUID. Ensures administrator role integrity is preserved before committing.

**Arguments:**

-   `uuid: UUID` – The UUID of the user to delete.

**Returns:**

-   `None`

**Raises:**

-   `HTTPException` – If deleting an administrator would violate role integrity.

---

#### `create_user`

Creates a new user (administrator or client), inserting them into the database with hashed password and assigned roles/groups.

**Arguments:**

-   `user_data: CreateUserForm` [<sub>ref</sub>](#createuserform) – Data for the user being created.

**Returns:**

-   `AnyUser` [<sub>ref</sub>](#anyuser) – The created user record.

---

#### `modify_user`

Modifies an existing user’s data (username, email, name, surname, roles, or groups). Ensures proper updates for administrators and clients.

**Arguments:**

-   `logged_in_user: AnyUser` [<sub>ref</sub>](#anyuser) – The user performing the modification.
-   `user_uuid: UUID` – The UUID of the user being modified.
-   `modification_data: ModifyUserForm` [<sub>ref</sub>](#modifyuserform) – The modifications to apply.

**Returns:**

-   `AnyUser` [<sub>ref</sub>](#anyuser) – The updated user object, or `None` if not found.

---

#### `change_user_password`

Changes the password of a user, ensuring it meets complexity requirements.

**Arguments:**

-   `uuid: UUID` – The user’s UUID.
-   `new_password: str` – The new password to set.

**Returns:**

-   `None`

**Raises:**

-   `HTTPException` – If the user does not exist or the password does not meet requirements.

---

#### `update_user_last_active`

Updates the `last_active` timestamp of a user to the current time.

**Arguments:**

-   `user: AnyUser` [<sub>ref</sub>](#anyuser) – The user whose activity is being updated.

**Returns:**

-   `None`

---

#### `get_group_by_field`

Fetches a group by a given field (e.g., `uuid`, `name`) and attaches its related users.

**Arguments:**

-   `field_name: str` – The database column name to filter by.
-   `value: str` – The field value to match.

**Returns:**

-   `Group | None` – The matched group object with its users, or `None` if not found.

---

#### `get_group_by_name`

Fetches a group by its **name**.

**Arguments:**

-   `name: str` – The group name.

**Returns:**

-   `Group | None` [<sub>ref&nbsp;</sub>](#Group) – The matched group object, or `None` if not found.

---

#### `get_group_by_uuid`

Fetches a group by its **UUID**.

**Arguments:**

-   `uuid: UUID` – The UUID of the group.

**Returns:**

-   `Group | None` [<sub>ref&nbsp;</sub>](#Group) – The matched group object, or `None` if not found.

---

#### `get_all_groups`

Fetches all groups from the database and attaches all linked clients.

**Returns:**

-   `dict[UUID, Group]` [<sub>ref&nbsp;</sub>](#Group) – A dictionary mapping group UUIDs to group objects.

---

#### `delete_group_by_uuid`

Deletes a group by its UUID.

**Arguments:**

-   `uuid: UUID` – The UUID of the group.

**Raises:**

-   `HTTPException` – If the group does not exist.

---

#### `create_group`

Creates a new group and assigns clients to it.

**Arguments:**

-   `group_data: CreateGroupForm` [<sub>(ref)&nbsp;</sub>](#creategroupform) – The group creation data.

**Returns:**

-   `Group` [<sub>ref&nbsp;</sub>](#Group) – The created group object with its assigned users.

**Raises:**

-   `HTTPException(409)` – If a group with the same name already exists.
-   `HTTPException(400)` – If the group name is too long or a client UUID is invalid.

---

#### `update_user_groups`

Updates the set of groups a client belongs to by calculating differences between old and new group memberships.

**Arguments:**

-   `user_uuid: UUID` – The UUID of the client.
-   `old_groups: set[UUID] | list[UUID]` – The client’s current groups.
-   `new_groups: set[UUID] | list[UUID]` – The client’s desired groups.

---

#### `join_user_to_group`

Adds a client to a group.

**Arguments:**

-   `group_uuid: UUID` – The UUID of the group.
-   `client_uuid: UUID` – The UUID of the client.

**Raises:**

-   `HTTPException(400)` – If the group or client does not exist.

---

#### `remove_user_from_group`

Removes a client from a group.

**Arguments:**

-   `group_uuid: UUID` – The UUID of the group.
-   `client_uuid: UUID` – The UUID of the client.

**Raises:**

-   `HTTPException(400)` – If the group or client does not exist.

---

#### `get_role_by_field`

Fetches a role by a specified field and attaches all associated administrators.

**Arguments:**

-   `field_name: str` – Database column to filter by.
-   `value: str` – Value to match in the specified column.

**Returns:**

-   `Role | None` [<sub>ref&nbsp;</sub>](#Role) – The matched role object with its assigned administrators, or `None` if not found.

---

#### `get_role_by_name`

Fetches a role by its **name**.

**Arguments:**

-   `name: str` – The role name.

**Returns:**

-   `Role | None` [<sub>ref&nbsp;</sub>](#Role) – The matched role object.

---

#### `get_role_by_uuid`

Fetches a role by its **UUID**.

**Arguments:**

-   `uuid: UUID` – The UUID of the role.

**Returns:**

-   `Role | None` [<sub>ref&nbsp;</sub>](#Role) – The matched role object.

---

#### `get_all_roles`

Fetches all roles and attaches administrators assigned to each role.

**Returns:**

-   `dict[UUID, Role]` [<sub>ref&nbsp;</sub>](#Role) – A dictionary mapping role UUIDs to role objects with administrators.

---

#### `verify_role_integrity`

Verifies that all assigned roles together cover the full set of system permissions.

**Arguments:**

-   `cursor: Cursor` – Database cursor to execute role queries.

**Returns:**

-   `bool` – `True` if permission integrity is maintained, otherwise `False`.

---

#### `grant_role_to_user`

Grants a role to an administrator user if the logged-in user has sufficient permissions.

**Arguments:**

-   `logged_in_user: AnyUser` [<sub>ref&nbsp;</sub>](#AnyUser) – The administrator performing the action.
-   `role_uuid: UUID` – The UUID of the role to grant.
-   `user_uuid: UUID` – The UUID of the administrator receiving the role.

**Raises:**

-   `HTTPException(400)` – If the role or administrator does not exist.
-   `HTTPException(403)` – If the logged-in user lacks permissions for this role.

---

#### `revoke_role_from_user`

Revokes a role from an administrator user, ensuring that permission integrity is maintained.

**Arguments:**

-   `logged_in_user: AnyUser` [<sub>ref&nbsp;</sub>](#AnyUser) – The administrator performing the action.
-   `role_uuid: UUID` – The UUID of the role to revoke.
-   `administrator_uuid: UUID` – The UUID of the administrator losing the role.

**Raises:**

-   `HTTPException(400)` – If the role or administrator does not exist, or revocation would break permission integrity.
-   `HTTPException(403)` – If the logged-in user lacks permissions for this role.

---

#### `update_user_roles`

Updates a user’s assigned roles, adding new roles and removing old ones as necessary. This function grants and revokes roles one at a time to ensure that permission integrity is maintained

**Arguments:**

-   `logged_in_user: AnyUser` [<sub>ref&nbsp;</sub>](#AnyUser) – The administrator performing the update.
-   `user_uuid: UUID` – The UUID of the user whose roles are being updated.
-   `old_roles: set[UUID] | list[UUID]` – Current roles of the user.
-   `new_roles: set[UUID] | list[UUID]` – Desired roles of the user.

---

</details>
</details>
<details open>
<summary>

## Authentication Module

_This module is responsible for providing authentication to the application. It exports various functions for verifying and hashing credentials, as well as validating and generating access tokens._

</summary>

<details open>
<summary>

### Models

</summary>

#### `Token`

Represents a JWT token string retrieved from an OAuth2 password bearer scheme. Used as a dependency in FastAPI routes to automatically extract the token from requests.

**Type:** `Type Alias / Dependency`

**Type Details:**

-   `str` – The token string extracted from the request header using `Depends(oauth2_scheme)`.

---

#### `TokenTypes`

Specifies the type of token.

**Type:** `Literal`

**Values:**

-   `'access'` – Represents an access token.
-   `'refresh'` – Represents a refresh token.

---

#### `Tokens`

Represents a pair of JWT tokens (access and refresh) issued for a user.

**Type:** `Pydantic Model`

**Fields:**

-   `access_token: Token` [<sub>(ref)&nbsp;</sub>](#token) – The access token string.
-   `refresh_token: Token` [<sub>(ref)&nbsp;</sub>](#token) – The refresh token string.

---

</details>

<details open>
<summary>

### Functions

</summary>

#### `validate_user_token`

Validates a user token to ensure it matches the expected type and is not expired.

**Arguments:**

-   `token: Token` [<sub>(ref)&nbsp;</sub>](#token) – The token object to validate.
-   `token_type: TokenTypes` [<sub>(ref)&nbsp;</sub>](#tokentypes) – The type of token expected (e.g., access, refresh).

**Returns:**

-   `AnyUser` [<sub>(ref)&nbsp;</sub>](#anyuser) – The authenticated user object if the token is valid.

**Raises:**

-   `CredentialsException` – If the token is expired or invalid.

---

#### `authenticate_user`

Authenticates a user by verifying their username and password.

**Arguments:**

-   `username: str` – The username of the user.
-   `password: str` – The password to verify.

**Returns:**

-   `AnyUser` [<sub>(ref)&nbsp;</sub>](#anyuser) – The authenticated user object if credentials are correct.
-   `False` – If the credentials are invalid.

---

#### `get_authenticated_user`

Retrieves the authenticated user from an access token.

**Arguments:**

-   `token: Token` [<sub>(ref)&nbsp;</sub>](#token) – The access token of the user.

**Returns:**

-   `AnyUser` [<sub>(ref)&nbsp;</sub>](#anyuser) – The authenticated user object if the token is valid.

**Raises:**

-   `CredentialsException` – If the token is invalid or expired.
-   `InvalidTokenError` – If the token didn't match the expected type.

---

#### `get_authenticated_administrator`

Retrieves the authenticated administrator from an access token and ensures the user has administrative privileges.

**Arguments:**

-   `token: Token` [<sub>(ref)&nbsp;</sub>](#token) – The access token of the user.

**Returns:**

-   `Administrator` [<sub>(ref)&nbsp;</sub>](#administrator) – The administrator user object if authentication and authorization succeed.

**Raises:**

-   `CredentialsException` – If the token is invalid or expired.
-   `InvalidTokenError` – If the token didn't match the expected type.
-   `HTTPException` – If the user does not have administrative permissions (status code 403).

---

#### `get_user_from_refresh_token`

Retrieves the authenticated user from a refresh token.

**Arguments:**

-   `token: Token` [<sub>(ref)&nbsp;</sub>](#token) – The refresh token of the user.

**Returns:**

-   `AnyUser` [<sub>(ref)&nbsp;</sub>](#anyuser) – The authenticated user object if the refresh token is valid.

**Raises:**

-   `CredentialsException` – If the token is invalid or expired.
-   `InvalidTokenError` – If the token didn't match the expected type.

---

#### `verify_password`

Verifies whether a plain-text password matches a hashed password.

**Arguments:**

-   `plain_password: str` – The plain-text password to verify.
-   `hashed_password: str` – The hashed password to compare against.

**Returns:**

-   `bool` – `True` if the password matches, otherwise `False`.

---

#### `hash_password`

Hashes a plain-text password using the configured password hashing context.

**Arguments:**

-   `plain_password: str` – The plain-text password to hash.

**Returns:**

-   `str` – The securely hashed password.

---

#### `create_token`

Creates a JWT token of the specified type with the given payload and expiration time.

**Arguments:**

-   `type: TokenTypes` [<sub>(ref)&nbsp;</sub>](#tokentypes) – The type of token to create (e.g., access, refresh).
-   `data: dict` – The payload data to include in the token.
-   `expires_delta: timedelta` – The time duration after which the token will expire.

**Returns:**

-   `Token` [<sub>(ref)&nbsp;</sub>](#token) – The encoded JWT token.

---

#### `create_access_token`

Creates an access token with the given payload and expiration time.

**Arguments:**

-   `data: dict` – The payload data to include in the token.
-   `expires_delta: timedelta` – The time duration after which the token will expire.

**Returns:**

-   `Token` [<sub>(ref)&nbsp;</sub>](#token) – The encoded access token.

---

#### `create_refresh_token`

Creates a refresh token with the given payload and expiration time.

**Arguments:**

-   `data: dict` – The payload data to include in the token.
-   `expires_delta: timedelta` – The time duration after which the token will expire.

**Returns:**

-   `Token` [<sub>(ref)&nbsp;</sub>](#token) – The encoded refresh token.

---

#### `get_user_tokens`

Generates both access and refresh tokens for a given user.

**Arguments:**

-   `user: AnyUser` [<sub>(ref)&nbsp;</sub>](#anyuser) – The user for whom the tokens are being created.

**Returns:**

-   `Tokens` [<sub>(ref)&nbsp;</sub>](#tokens) – An object containing `access_token` and `refresh_token`.

---

#### `is_token_of_type`

Checks whether a JWT payload corresponds to a specific token type.

**Arguments:**

-   `payload: dict` – The decoded JWT payload.
-   `token_type: TokenTypes` [<sub>(ref)&nbsp;</sub>](#tokentypes) – The type to check against (e.g., access, refresh).

**Returns:**

-   `bool` – `True` if the payload matches the token type, otherwise `False`.

---

#### `is_access_token`

Determines whether a JWT payload is an access token.

**Arguments:**

-   `payload: dict` – The decoded JWT payload.

**Returns:**

-   `bool` – `True` if the payload is an access token, otherwise `False`.

---

#### `is_refresh_token`

Determines whether a JWT payload is a refresh token.

**Arguments:**

-   `payload: dict` – The decoded JWT payload.

**Returns:**

-   `bool` – `True` if the payload is a refresh token, otherwise `False`.

---

</details>

<details open>
<summary>

### Dependency Annotations

</summary>

#### `DependsOnAdministrativeAuthentication`

**Type:** `Annotated Type`

Dependency annotation for FastAPI routes that require administrator authentication.

**Returns:**  
`Administrator` [<sub>(ref)&nbsp;</sub>](#administrator) – The authenticated administrator object.

**Raises:**

-   `HTTPException` – If the user is not an administrator or token validation fails.

---

#### `DependsOnAuthentication`

**Type:** `Annotated Type`

Dependency annotation for FastAPI routes that require user authentication.

**Returns:**  
`AnyUser` [<sub>(ref)&nbsp;</sub>](#anyuser) – The authenticated user object.

**Raises:**

-   `CredentialsException` – If token validation fails.

---

#### `DependsOnRefreshToken`

**Type:** `Annotated Type`

Dependency annotation for FastAPI routes that require a valid refresh token.

**Returns:**  
`AnyUser` [<sub>(ref)&nbsp;</sub>](#anyuser) – The authenticated user object associated with the refresh token.

**Raises:**

-   `CredentialsException` – If token validation fails.

---

</details>

</details>

</details>
</details>
<details open>
<summary>

## Postgresql Module

_This module is responsible for managing PostgreSQL database interactions using a connection pool.  
It provides functions to execute queries and return results as raw dictionaries or validated Pydantic models._

</summary>

<details open>

<summary>

### Models

</summary>

#### `InvalidFieldNameException`

Raised when attempting to query a field that is not allowed or does not exist in the table.

**Extends:** `Exception`

**Fields:**
- `field_name: str` — The name of the invalid field that triggered the exception.

---

#### `RecordNotFoundException`

Raised when a record with the specified UUID cannot be found in the database.

**Extends:** `Exception`

**Fields:**
- `uuid: UUID` — The UUID of the record that was not found.


</details>

<details open>

<summary>

### Functions

</summary>

#### `select_one`

Executes a `SELECT` query and returns the first row.

**Arguments:**

-   `query: str` – The SQL query string.
-   `params: Params | None` – Query parameters for substitution (optional).

**Returns:**

-   `dict[str, any] | None` – The first row of the result as a dictionary, or `None` if no rows were found.

---

#### `select_rows`

Executes a `SELECT` query and returns all rows.

**Arguments:**

-   `query: str` – The SQL query string.
-   `params: Params | None` – Query parameters for substitution (optional).

**Returns:**

-   `list[dict[str, any]]` – A list of result rows as dictionaries.

---

#### `select_single_field`

Executes a `SELECT` query and extracts values from a single column.

**Arguments:**

-   `key_name: str` – The column name whose values should be extracted.
-   `query: str` – The SQL query string.
-   `params: Params | None` – Query parameters for substitution (optional).

**Returns:**

-   `list[any]` – A list of values from the specified column.

---

#### `select_schema`

Executes a `SELECT` query and validates each row against a given Pydantic model.

**Arguments:**

-   `model: Type[T]` – The Pydantic model class for validation.
-   `query: str` – The SQL query string.
-   `params: Params | None` – Query parameters for substitution (optional).

**Returns:**

-   `list[T]` – A list of validated Pydantic model instances.

---

#### `select_schema_dict`

Executes a `SELECT` query, validates each row against a Pydantic model, and maps them by a key.

**Arguments:**

-   `model: Type[T]` – The Pydantic model class for validation.
-   `key_name: str` – The column name to use as dictionary keys.
-   `query: str` – The SQL query string.
-   `params: Params | None` – Query parameters for substitution (optional).

**Returns:**

-   `dict[str, T]` – A dictionary mapping the given column’s values to validated Pydantic model instances.

---

#### `select_schema_one`

Executes a `SELECT` query and validates the first row against a given Pydantic model.

**Arguments:**

-   `model: Type[T]` – The Pydantic model class for validation.
-   `query: str` – The SQL query string.
-   `params: Params | None` – Query parameters for substitution (optional).

**Returns:**

-   `Optional[T]` – A validated Pydantic model instance if a row exists, otherwise `None`.

---

</details>

<details open>

<summary>

### Service Classes

</summary>

#### `SimpleTableManager`

_This class provides a convenient interface for interacting with a single database table. It standardizes CRUD operations and ensures consistent data validation and parsing. It is assumed that the primary key of the table is the `uuid` column._

**Fields:**
- `table_name: str` - The name of the database table managed by the current class instance.
- `allowed_fields_for_select: set[str]` - A set of column names that are permitted to be used in SELECT queries when filtering records. This prevents filtering by unauthorized or sensitive fields. Filtering by `uuid` is always allowed.
- `model_in_db: Type[DBModel]` - A Pydantic model representing the exact structure of a row stored in the database.
- `model: Type[MainModel]` - A Pydantic model representing the format in which records are returned from this class.
- `model_creation_args: Type[CreationModel]` - A Pydantic model defining which fields are allowed or required when creating a new record.
- `transform_record: Callable[[DBModel], MainModel]` - A function that converts a database model (`model_in_db`) into the output model (`model`). Used for mapping DB structure into the final representation.

**Methods:**
- `get_record_by_field(field_name: str, value: str) -> Optional[MainModel]`<br/>
Retrieves the first database record where the specified column (`field_name`) matches the given value.
The raw database result is validated using `model_in_db` and then converted to the output model type using the `transform_record` callback. 
Raises the `InvalidFieldNameException` [<sub>(ref)&nbsp;</sub>](#invalidfieldnameexception) when the provided `field_name` is not allowed.
- `get_records_by_field(fields: dict[str, str]) -> Optional[MainModel]`<br/>
Retrieves the first database record where the specified columns (`fields`) match the given values.
The raw database result is validated using `model_in_db` and then converted to the output model type using the `transform_record` callback. 
Raises the `InvalidFieldNameException` [<sub>(ref)&nbsp;</sub>](#invalidfieldnameexception) when the provided `field_name` is not allowed
- `get_record_by_uuid(uuid: UUID) -> Optional[MainModel]`<br/>
A convenience method for retrieving a record by its `uuid`.
- `get_all_records() -> dict[UUID, MainModel]`<br/>
Retrieves all the records in the table, validated using `model_in_db` and then converted to the output model type using the `transform_record` callback.
- `get_all_records_matching() -> dict[UUID, MainModel]`<br/>
Retrieves all the records where the specified column (`field_name`) matches the given value, validated using `model_in_db` and then converted to the output model type using the `transform_record` callback.
- `create_record(form: CreationModel)`<br/>
Creates a new record in the table using the validated input data.
- `remove_record(uuid: UUID)`<br/>
Removes the record from the table. Raises the `RecordNotFoundException` [<sub>(ref)&nbsp;</sub>](#recordnotfoundexception) if the record with the provided `uuid`` does not exist.
- `modify_record_field(uuid: UUID, field_name: str, new_value: any)`
Modifies the specified field in the record identified by the given `uuid`. Raises the `RecordNotFoundException` [<sub>(ref)&nbsp;</sub>](#recordnotfoundexception) if the record with the provided `uuid`` does not exist.

</details>

</details>

<details open>

<summary>

## Machines Module

_This module provides required machine state retrieval functions as well as state management functions such as starting, stopping, creation, deletion, modification of the machines._

</summary>

<details open>

<summary>

### Models

</summary>

#### `MachineData`

Parent class containing properties required for every machine request.

**Type:**  `Pydantic Model`

**Fields:**  
- `uuid: UUID` – Unique identifier for the machine.  
- `group: str | None` – Group to which the machine belongs (e.g., `"desktop"`, `"server"`).  
- `group_member_id: int | None` – Unique identifier for the machine within its group.  
- `owner: AdministratorInDB | None` – Administrator who owns the machine.  
- `assigned_clients: dict[UUID, ClientInDB]` – Mapping of assigned clients by UUID.  
- `port: int | None` – Transport layer port used by the VM.  
- `domain: str | None` – Proxy domain for the VM’s Apache Guacamole site.

---

#### `MachineState`

Extends [MachineData](#machinedata) with runtime state information.  
This data is typically requested at short intervals (1–3 seconds) when displaying live machine status.

**Type:**  `Pydantic Model`

**Fields:**  
- `active: bool` – Whether the machine is online.  
- `loading: bool` – Whether the machine is in a transitional state between offline and online.  
- `active_connections: list | None` – List of active client IP addresses (if available).  
- `cpu: int` – CPU usage percentage (`0–100`).  
- `ram_max: int | None` – Total assigned RAM (in MiB).  
- `ram_used: int | None` – Currently used RAM (in MiB).  
- `uptime: int | None` – Machine uptime (in seconds).

---

#### `MachineMetadata`

Represents metadata associated with a machine.

**Type:**  `Pydantic Model`

**Fields:**  
- `tag: str` – Metadata key.  
- `value: str` – Metadata value.

---

#### `MachineDisk`

Represents a disk assigned to a virtual machine.

**Type:**  `Pydantic Model`

**Fields:**  
- `name: str` – Disk name.  
- `filepath: str` – Filesystem path to the disk.  
- `size: int` – Disk size in MiB.  
- `type: Literal["raw", "qcow2", "qed", "qcow", "luks", "vdi", "vmdk", "vpc", "vhdx"]` – Disk type/format.

---

#### `MachineNetworkInterfaces`

Represents a network interface assigned to a virtual machine.

**Type:**  `Pydantic Model`

**Fields:**  
- `name: str` – Network interface name.

---

#### `MachineParameters`

Parent class containing parameters required to create a machine.

**Type:**  `Pydantic Model`

**Fields:**  
- `name: str` – Unique machine name within a host (UUID + title).  
- `title: str` – Short description of the machine (no newlines allowed).  
- `description: Optional[str]` – Optional longer description of the machine.  
- `metadata: list[MachineMetadata]` – List of machine metadata entries (tag + value).  
- `ram: int` – Amount of RAM assigned to the VM (in MiB).  
- `vcpu: int` – Number of virtual CPUs assigned to the VM.  
- `os_type: str` – Operating system type.  
- `disks: list[MachineDisk]` – List of disks assigned to the VM.  
- `username: str` – Privileged user’s username.  
- `password: str` – Hash of the privileged user’s password.  
- `network_interfaces: list[MachineNetworkInterfaces]` – List of assigned network interfaces.

---

<details open>

<summary>

### Functions

</summary>

#### `get_machine_owner`

Retrieves the administrator who owns a given machine.

**Arguments:**  
- `machine_uuid: UUID` – UUID of the machine.

**Returns:**  
- `AdministratorInDB | None` – The owner of the machine, or `None` if not found.

---

#### `get_clients_assigned_to_machine`

Retrieves clients assigned to a given machine.

**Arguments:**  
- `machine_uuid: UUID` – UUID of the machine.

**Returns:**  
- `dict[UUID, ClientInDB]` – A mapping of client UUIDs to their database entries.

---

#### `get_user_machine_uuids`

Retrieves all machine UUIDs owned by a given administrator.

**Arguments:**  
- `owner_uuid: UUID` – UUID of the administrator.

**Returns:**  
- `list[UUID]` – List of machine UUIDs owned by the user.

---

#### `check_machine_ownership`

Checks whether a user is the owner of a specific machine.

**Arguments:**  
- `machine_uuid: UUID` – UUID of the machine.  
- `user_uuid: UUID` – UUID of the user.

**Returns:**  
- `bool` – `True` if the user owns the machine, otherwise `False`.

---

#### `get_element_from_machine_xml`

Parses a libvirt domain’s XML and retrieves a nested element.

**Arguments:**  
- `machine: libvirt.virDomain` – The virtual machine object.  
- `*tags: str` – A sequence of XML tag paths.

**Returns:**  
- `ElementTree.Element | None` – The found element, or `None` if not found.

---

#### `get_element_from_machine_xml_as_text`

Retrieves the text content of a nested XML element in a libvirt domain.

**Arguments:**  
- `machine: libvirt.virDomain` – The virtual machine object.  
- `*tags: str` – A sequence of XML tag paths.

**Returns:**  
- `str | None` – The element’s text, or `None` if not found.

---

#### `get_machine_data`

Retrieves machine metadata from libvirt and database sources.

**Arguments:**  
- `machine: libvirt.virDomain` – The virtual machine object.

**Returns:**  
- `MachineData` – A data model containing machine details (UUID, owner, group, clients, port, etc.).

---

#### `get_machine_data_by_uuid`

Fetches machine data using its UUID.

**Arguments:**  
- `uuid: UUID` – UUID of the machine.

**Returns:**  
- `MachineData | None` – The machine data if found, otherwise `None`.

**Raises:**  
- `HTTPException (503)` – If the libvirt service is unavailable.

---

#### `get_all_machines`

Retrieves all machines from libvirt.

**Returns:**  
- `dict[UUID, MachineData]` – Mapping of machine UUIDs to their data models.

**Raises:**  
- `HTTPException (503)` – If the libvirt service is unavailable.

---

#### `get_user_machines`

Retrieves all machines owned by a given administrator.

**Arguments:**  
- `owner_uuid: UUID` – UUID of the administrator.

**Returns:**  
- `dict[UUID, MachineData]` – Mapping of machine UUIDs to their data models.

---

#### `get_machine_state`

Retrieves the runtime state of a virtual machine.

**Arguments:**  
- `machine: libvirt.virDomain` – The virtual machine object.

**Returns:**  
- `MachineState` – A validated model containing state details (online status, CPU, RAM, uptime, etc.).

---

#### `get_machine_states_by_uuids`

Fetches the runtime state of multiple machines by UUID.

**Arguments:**  
- `machine_uuids: list[UUID] | set[UUID]` – List/Set of machine UUIDs.

**Returns:**  
- `dict[UUID, MachineState]` – Mapping of UUIDs to their runtime states. If the machine doesn't respond it's ommited in the return dictionary.

---

#### `check_machine_existence`

Checks whether a machine exists in libvirt.

**Arguments:**  
- `uuid: UUID` – UUID of the machine.

**Returns:**  
- `bool` – `True` if the machine exists, otherwise `False`.

---

</details>
<details open>

<summary>

## WebSocket Module

_This module is responsible for unifying WebSockets across the entire application. It features handlers expanding on the WebSocket functionalities._

</summary>

<details open>

<summary>

### Models

</summary>

#### `Command`

Represents a client message sent through the socket to the API; defines base parameters required for every message sent by the client.

**Type:** `Pydantic Model`

**Fields:**
- `method: str` – Defines the command type e.g. "SUBSCRIPTION".
- `access_token: str` – Valid authentication token.
- `uuid: UUID` – A unique identifier of the message. The response will include the same UUID, allowing the client to match responses to the corresponding commands. If not provided, a random UUID will be generated.

---

#### `CommandData`

Represents the data payload of a WebSocket command.

**Type:** `Pydantic Model`

**Fields:**
- `method: str` – defines the command type e.g. "SUBSCRIPTION".
- `uuid: UUID` – A unique identifier of the message. The response will include the same UUID, allowing the client to match responses to the corresponding commands. If not provided, a random UUID will be generated.

---

#### `ResponseMethods`

Defines the possible WebSocket response methods.

**Type:** `Literal`

**Values:**
- `"ACKNOWLEDGE"` – Indicates successful receipt or execution (similar to HTTP 200).  
- `"REJECT"` – Indicates an error or invalid request (similar to HTTP 4XX codes).  
- `"DATA"` – Response containing the data body.  


---

#### `Response`

Represents a server message sent through the socket to the client(s); defines base parameters client should expect for every server response.

**Type:** `Pydantic Model`

**Fields:**
- `method: ResponseMethods` [<sub>(ref)&nbsp;</sub>](#ResponseMethods) – Defines the response type.s
- `uuid: UUID` – The UUID of the initial command from the client. If not provided, a random UUID will be generated.

---

#### `AcknowledgeResponse`

Extends on the `Response` [<sub>(ref)&nbsp;</sub>](#Response) model - represents a ACKNOWLEDGE method response.

**Type:** `Pydantic Model`

**Fields:**
- `method: Literal["ACKNOWLEDGE]` – Constant value.
- `uuid: UUID` – The UUID of the initial command from the client. If not provided, a random UUID will be generated.
- `command: CommandData` [<sub>(ref)&nbsp;</sub>](#CommandData) – represents the initial command

---

#### `RejectResponse`

Extends on the `Response` [<sub>(ref)&nbsp;</sub>](#Response) model - represents a REJECT method response.

**Type:** `Pydantic Model`

**Fields:**
- `method: Literal["REJECT]` – Constant value.
- `reson: str` - Rejection reason if provided
- `uuid: UUID` – The UUID of the initial command from the client. If not provided, a random UUID will be generated.
- `command: CommandData` [<sub>(ref)&nbsp;</sub>](#CommandData) – represents the initial command

---

#### `DataResponse`

Extends on the `Response` [<sub>(ref)&nbsp;</sub>](#Response) model - represents a DATA method response.

**Type:** `Pydantic Model`

**Fields:**
- `method: Literal["DATA]` – Constant value.
- `uuid: UUID` – The UUID of the initial command from the client. If not provided, a random UUID will be generated.
- `body: dict | None` – Data response body.

---

#### `Subscription`

Represents an active WebSocket subscription and its associated resources.

**Type:** `Pydantic Model`

**Fields:**
- `websocket: WebSocket` – The active WebSocket connection.  
- `resources: set[UUID]` – Set of subscribed resource identifiers. 

---

#### `SubscriptionsDict`

Dictionary mapping WebSocket IDs to active subscriptions. The IDs are generated using the built-in python function: `id(websocket)`

**Type:** `dict[int, Subscription]`

---

</details>

<details open>

<summary>

### Service Classes

</summary>

#### `WebSocketHandler`

Designed for unified handling of the WebSockets across the application. Implements methods for sending standaridized responses.

**Fields:**
- `websocket: WebSocket` - The handled WebSocket connection.

**Methods:**

- `accept() -> None` (async)<br/>
    Accepts the WebSocket connection.  
- `close(code: int = 1000, reason: str | None = None) -> None` (async) <br/>
    Closes the WebSocket connection with optional code and reason.  
- `is_connected() -> bool` <br/>
    Returns `True` if both application and client states are connected, otherwise `False`.  
- `acknowledge(command: dict = {}) -> None` (async)<br/>
    Sends an acknowledgment response for the command.  
- `reject(command: dict = {}, reason: Exception | RaisedException | str | None = None) -> None` (async)<br/>
    Sends a rejection response for the command with optional reason.

---

#### `SubscriptionManager`

Manages active WebSocket subscriptions and optionally broadcasts data to subscribed clients. Provides methods to subscribe/unsubscribe WebSockets from specific resources, manage all subscriptions, and control continuous broadcasting.

**Extends:** `BaseModel`

**Fields:**
- `subscriptions: SubscriptionsDict` [<sub>(ref)&nbsp;</sub>](#subscriptionsdict) – Dictionary of active WebSocket subscriptions, keyed by WebSocket ID.  
- `broadcast_data: Callable[[SubscriptionsDict], Any] | None` – Optional function called to broadcast data to all subscriptions.  
- `broadcasting: bool` – Indicates whether a continuous broadcast loop is currently running.

**Methods:**
- `subscribe(websocket: WebSocket, resource_uuid: UUID) -> None`<br/> 
    Adds a WebSocket to the subscription list for a specific resource.  
- `unsubscribe(websocket: WebSocket, resource_uuid: UUID) -> None`<br/> 
    Removes a WebSocket from a specific resource subscription.  
- `set_subscriptions(websocket: WebSocket, resource_uuids: set[UUID]) -> None`<br/> 
    Sets all resource subscriptions for a WebSocket at once.  
- `unsubscribe_from_all(websocket: WebSocket) -> None`<br/> 
    Removes a WebSocket from all subscriptions.  
- `run_continuous_broadcast(intervalInSeconds) -> None` (async)<br/>
    Starts broadcasting data at the given interval for all subscriptions. Skips if broadcasting is already in progress.
- `stop_continous_broadcast() -> None`<br/> 
    Stops the continuous broadcasting loop.

</details>

</details>

</details>
