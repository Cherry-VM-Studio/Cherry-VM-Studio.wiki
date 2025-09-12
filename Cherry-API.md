Cherry API is a core component of the CVMS Stack, serving as an intermediate layer that bridges the frontend with low-level backend solutions. It provides the web application with HTML and WebSocket endpoints, enabling secure and streamlined data transfer.
<br/><br/>
# Table of Contents
- [Technologies used](#Technologies)
- [Structure](#Structure)
- [Documentation](#Documentation)
<br/><br/>
# Technologies
Cherry API is primarily built using functional Python, with certain modules following an object-oriented approach. Pydantic is used for defining data models and documenting variable types.<br/><br/>
The core of the API is built upon the FastAPI Library. Its other main dependencies include, but are not limited to:
- Libvirt Virtualization API - enabling direct interaction with virtual machines.
- Psycopg - responsible for connecting with the [CVMS' PostgreSQL Database](PostgreSQL-Database).
<br/><br/>
# Structure
<img width="400" height="560" alt="Modules hierarchy diagram" align="right" src="https://github.com/user-attachments/assets/0e33f6ee-bd10-4629-adbf-d50e5cca37a5" />

Cherry API structure's major principle is the seperation of modules. The FastAPI app object only directly references the top-level modules, which include:

- the `endpoints` module - defining the App's endpoints.
- the `exceptions` module - modifying the App's exception handlers.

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
- Modules can include submodules to improve code organization.
- It is recommended that the `__init__.py` file contains only exports, for example:
```py
from .constants import *
from .functions import *
from .models import *
```
### Using modules
It is recommended to avoid importing entire modules to prevent circular import issues.
<br/><br/>
# Documentation

<details>
<summary>

## Users Module

</summary>

_This module is responsible for retrieving and managing user data._

### `AccountTypes`

**Type:**  `Literal`

**Description:**  
Represents possible account types in the system.

**Values:**  
- `"administrative"` – Administrative account.  
- `"client"` – Client account.

---

### `GroupInDB`

**Type:**  `Pydantic Model`

**Description:**  
Represents a group stored in the database.

**Fields:**  
- `uuid: UUID` – Unique identifier of the group.  
- `name: str` – Name of the group.

---

### `RoleInDB`

**Type:**  `Pydantic Model`

**Description:**  
Represents a role stored in the database.

**Fields:**  
- `uuid: UUID` – Unique identifier of the role.  
- `name: str` – Name of the role.  
- `permissions: int` – Permission level (bitmask or numeric value).

---

### `AdministratorInDB`

**Type:**  `Pydantic Model`

**Description:**  
Represents an administrator account stored in the database.

**Fields:**  
- `uuid: UUID` – Unique identifier of the administrator.  
- `password: str` – Hashed password.  
- `username: str` – Username of the administrator.  
- `email: str | None` – Optional email address.  
- `name: str | None` – Optional first name.  
- `surname: str | None` – Optional surname.  
- `creation_date: date` – Date of account creation. Defaults to today.  
- `last_active: datetime | None` – Last login timestamp.  
- `disabled: bool` – Whether the account is disabled. Defaults to `False`.

---

### `ClientInDB`

**Type:**  `Pydantic Model`

**Description:**  
Represents a client account stored in the database.

**Fields:**  
- `uuid: UUID` – Unique identifier of the client.  
- `password: str` – Hashed password.  
- `username: str` – Username of the client.  
- `email: str | None` – Optional email address.  
- `name: str | None` – Optional first name.  
- `surname: str | None` – Optional surname.  
- `creation_date: date` – Date of account creation. Defaults to today.  
- `last_active: datetime | None` – Last login timestamp.  
- `disabled: bool` – Whether the account is disabled. Defaults to `False`.

---

### `AdministratorsRoles`

**Type:**  `Pydantic Model`

**Description:**  
Represents the database relation between administrators and their roles.

**Fields:**  
- `administrator_uuid: UUID` – Identifier of the administrator.  
- `role_uuid: UUID` – Identifier of the role.

---

### `ClientsGroups`

**Type:**  `Pydantic Model`

**Description:**  
Represents the database relation between clients and their groups.

**Fields:**  
- `client_uuid: UUID` – Identifier of the client.  
- `group_uuid: UUID` – Identifier of the group.

---

### `AnyUserInDB`

**Type:**  `Union`

**Description:**  
Represents any user type stored in the database.  

**Possible Values:**  
- `AdministratorInDB` [<sub>(ref)&nbsp;</sub>](#administratorindb)  
- `ClientInDB` [<sub>(ref)&nbsp;</sub>](#clientindb)

---

### `Group`

**Type:**  `Pydantic Model`

**Description:**  
API response model extending `GroupInDB` [<sub>(ref)&nbsp;</sub>](#groupindb) with associated users.

**Fields:**  
- `uuid: UUID` – Group ID.  
- `name: str` – Group name.  
- `users: list[ClientInDB]` [<sub>(ref)&nbsp;</sub>](#clientindb) – Users in the group.

---

### `Role`

**Type:**  `Pydantic Model`

**Description:**  
API response model extending `RoleInDB` [<sub>(ref)&nbsp;</sub>](#roleindb) with associated administrators.

**Fields:**  
- `uuid: UUID` – Role ID.  
- `name: str` – Role name.  
- `permissions: int` – Permission level.  
- `users: list[AdministratorInDB]` [<sub>(ref)&nbsp;</sub>](#administratorindb) – Administrators with this role.

---

### `Administrator`

**Type:**  `Pydantic Model`

**Description:**  
API response model extending `AdministratorInDB` [<sub>(ref)&nbsp;</sub>](#administratorindb) with additional fields for account type, roles, and permissions.

**Fields:**  
- `uuid: UUID` – Unique identifier of the administrator.  
- `password: str` – Hashed password.  
- `username: str` – Username of the administrator.  
- `email: str | None` – Optional email address.  
- `name: str | None` – Optional first name.  
- `surname: str | None` – Optional surname.  
- `creation_date: date` – Date of account creation. Defaults to today.  
- `last_active: datetime | None` – Last login timestamp.  
- `disabled: bool` – Whether the account is disabled. Defaults to `False`.  
- `account_type: Literal["administrative"]` – Always `"administrative"`.  
- `roles: list[RoleInDB]` [<sub>(ref)&nbsp;</sub>](#roleindb) – Roles assigned to the administrator.  
- `permissions: int` – Permission level.  

---

### `Client`

**Type:**  `Pydantic Model`

**Description:**  
API response model extending `ClientInDB` [<sub>(ref)&nbsp;</sub>](#clientindb) with account type and groups.

**Fields:**  
- `uuid: UUID` – Unique identifier of the client.  
- `password: str` – Hashed password.  
- `username: str` – Username of the client.  
- `email: str | None` – Optional email address.  
- `name: str | None` – Optional first name.  
- `surname: str | None` – Optional surname.  
- `creation_date: date` – Date of account creation. Defaults to today.  
- `last_active: datetime | None` – Last login timestamp.  
- `disabled: bool` – Whether the account is disabled. Defaults to `False`.  
- `account_type: Literal["client"]` – Always `"client"`.  
- `groups: list[GroupInDB]` [<sub>(ref)&nbsp;</sub>](#groupindb) – Groups the client belongs to.  

---

### `AnyUser`

**Type:**  `Union`

**Description:**  
Represents any user type in API responses.  

**Possible Values:**  
- `Administrator` [<sub>(ref)&nbsp;</sub>](#administrator)  
- `Client` [<sub>(ref)&nbsp;</sub>](#client)

---

### `CreatedGroup`

**Type:**  `Pydantic Model`

**Description:**  
Request model for creating a new group. Extends `Group` [<sub>(ref)&nbsp;</sub>](#group) and auto-generates a UUID on initialization.

**Fields:**  
- `uuid: UUID | None` – Auto-generated UUID even if one was provided.  
- `name: str` – Group name.  
- `users: list[UUID]` – UUIDs of users in the group.

---

### `CreateAdministratorForm`

**Type:**  `Pydantic Model`

**Description:**  
Request model for creating a new administrator. Extends `Administrator` [<sub>(ref)&nbsp;</sub>](#administrator) and auto-generates a UUID on initialization.

**Fields:**  
- `uuid: UUID | None` – Auto-generated UUID even if one was provided.  
- `username: str` – Username of the administrator.  
- `password: str` – Hashed password.  
- `email: str | None` – Optional email address.  
- `name: str | None` – Optional first name.  
- `surname: str | None` – Optional surname.  
- `creation_date: date` – Date of account creation. Defaults to today.  
- `last_active: datetime | None` – Last login timestamp.  
- `disabled: bool` – Whether the account is disabled. Defaults to `False`.  
- `roles: list[UUID]` – UUIDs of assigned roles.  

---

### `CreateClientForm`

**Type:**  `Pydantic Model`

**Description:**  
Request model for creating a new client. Extends `Client` [<sub>(ref)&nbsp;</sub>](#client) and auto-generates a UUID on initialization.

**Fields:**  
- `uuid: UUID | None` – Auto-generated UUID even if one was provided.  
- `username: str` – Username of the client.  
- `password: str` – Hashed password.  
- `email: str | None` – Optional email address.  
- `name: str | None` – Optional first name.  
- `surname: str | None` – Optional surname.  
- `creation_date: date` – Date of account creation. Defaults to today.  
- `last_active: datetime | None` – Last login timestamp.  
- `disabled: bool` – Whether the account is disabled. Defaults to `False`.  
- `groups: list[UUID]` – UUIDs of assigned groups.  
- Other inherited fields from `Client` [<sub>(ref)&nbsp;</sub>](#client).  

---

### `CreateUserForm`

**Type:**  `Union`

**Description:**  
Represents any valid form for creating a user.  

**Possible Values:**  
- `CreateAdministratorForm` [<sub>(ref)&nbsp;</sub>](#createadministratorform)  
- `CreateClientForm` [<sub>(ref)&nbsp;</sub>](#createclientform)

---

### `ModifyUserForm`

**Type:**  `Pydantic Model`

**Description:**  
Request model for modifying user details.

**Fields:**  
- `username: str | None` – New username.  
- `email: str | None` – New email.  
- `name: str | None` – New first name.  
- `surname: str | None` – New surname.  
- `roles: list[UUID] | None` – New roles for administrator users.  
- `groups: list[UUID] | None` – New groups for client users.

---

### `Filters`

**Type:**  `Pydantic Model`

**Description:**  
Represents filter parameters for querying users.

**Fields:**  
- `account_type: AccountTypes` [<sub>(ref)&nbsp;</sub>](#accounttypes) `| None` – Filter by account type.  
- `group: UUID | None` – Filter by group ID.  
- `role: UUID | None` – Filter by role ID.

---

</details>
<details>
<summary>

## Authentication Module

</summary>

_This module is responsible for providing authentication to the application. It exports various functions for verifying and hashing credentials, as well as validating and generating access tokens._

---

### `Token`

**Type:**  `Type Alias / Dependency`

**Description:**  
Represents a JWT token string retrieved from an OAuth2 password bearer scheme. Used as a dependency in FastAPI routes to automatically extract the token from requests.

**Type Details:**  
- `str` – The token string extracted from the request header using `Depends(oauth2_scheme)`.

---

### `TokenTypes`

**Type:**  `Literal`

**Description:**  
Specifies the type of token.

**Values:**  
- `'access'` – Represents an access token.  
- `'refresh'` – Represents a refresh token.

---

### `Tokens`

**Type:**  `Pydantic Model`

**Description:**  
Represents a pair of JWT tokens (access and refresh) issued for a user.

**Fields:**  
- `access_token: Token` [<sub>(ref)&nbsp;</sub>](#token) – The access token string.  
- `refresh_token: Token` [<sub>(ref)&nbsp;</sub>](#token) – The refresh token string.

---

### `validate_user_token`

**Type:**  `Function`

**Description:**  
Validates a user token to ensure it matches the expected type and is not expired.

**Arguments:**  
- `token: Token` [<sub>(ref)&nbsp;</sub>](#token) – The token object to validate.  
- `token_type: TokenTypes` [<sub>(ref)&nbsp;</sub>](#tokentypes) – The type of token expected (e.g., access, refresh).

**Returns:**  
- `AnyUser` [<sub>(ref)&nbsp;</sub>](#anyuser) – The authenticated user object if the token is valid.

**Raises:**  
- `InvalidTokenError` – If the token didn't match the expected type.  
- `CredentialsException` – If the token is expired or invalid.

---

### `authenticate_user`

**Type:**  `Function`

**Description:**  
Authenticates a user by verifying their username and password.

**Arguments:**  
- `username: str` – The username of the user.  
- `password: str` – The password to verify.

**Returns:**  
- `AnyUser` [<sub>(ref)&nbsp;</sub>](#anyuser) – The authenticated user object if credentials are correct.  
- `False` – If the credentials are invalid.

---

### `get_authenticated_user`

**Type:**  `Function`

**Description:**  
Retrieves the authenticated user from an access token.

**Arguments:**  
- `token: Token` [<sub>(ref)&nbsp;</sub>](#token) – The access token of the user.

**Returns:**  
- `AnyUser` [<sub>(ref)&nbsp;</sub>](#anyuser) – The authenticated user object if the token is valid.

**Raises:**  
- `CredentialsException` – If the token is invalid or expired.  
- `InvalidTokenError` – If the token didn't match the expected type.  

---

### `get_authenticated_administrator`

**Type:**  `Function`

**Description:**  
Retrieves the authenticated administrator from an access token and ensures the user has administrative privileges.

**Arguments:**  
- `token: Token` [<sub>(ref)&nbsp;</sub>](#token) – The access token of the user.

**Returns:**  
- `Administrator` [<sub>(ref)&nbsp;</sub>](#administrator) – The administrator user object if authentication and authorization succeed.

**Raises:**  
- `CredentialsException` – If the token is invalid or expired.  
- `InvalidTokenError` – If the token didn't match the expected type.  
- `HTTPException` – If the user does not have administrative permissions (status code 403).

---

### `get_user_from_refresh_token`

**Type:**  `Function`

**Description:**  
Retrieves the authenticated user from a refresh token.

**Arguments:**  
- `token: Token` [<sub>(ref)&nbsp;</sub>](#token) – The refresh token of the user.

**Returns:**  
- `AnyUser` [<sub>(ref)&nbsp;</sub>](#anyuser) – The authenticated user object if the refresh token is valid.

**Raises:**  
- `CredentialsException` – If the token is invalid or expired.  
- `InvalidTokenError` – If the token didn't match the expected type.  

---

### `verify_password`

**Type:**  `Function`

**Description:**  
Verifies whether a plain-text password matches a hashed password.

**Arguments:**  
- `plain_password: str` – The plain-text password to verify.  
- `hashed_password: str` – The hashed password to compare against.

**Returns:**  
- `bool` – `True` if the password matches, otherwise `False`.

---

### `hash_password`

**Type:**  `Function`

**Description:**  
Hashes a plain-text password using the configured password hashing context.

**Arguments:**  
- `plain_password: str` – The plain-text password to hash.

**Returns:**  
- `str` – The securely hashed password.

---

### `create_token`

**Type:**  `Function`

**Description:**  
Creates a JWT token of the specified type with the given payload and expiration time.

**Arguments:**  
- `type: TokenTypes` [<sub>(ref)&nbsp;</sub>](#tokentypes) – The type of token to create (e.g., access, refresh).  
- `data: dict` – The payload data to include in the token.  
- `expires_delta: timedelta` – The time duration after which the token will expire.

**Returns:**  
- `Token` [<sub>(ref)&nbsp;</sub>](#token) – The encoded JWT token.

---

### `create_access_token`

**Type:**  `Function`

**Description:**  
Creates an access token with the given payload and expiration time.

**Arguments:**  
- `data: dict` – The payload data to include in the token.  
- `expires_delta: timedelta` – The time duration after which the token will expire.

**Returns:**  
- `Token` [<sub>(ref)&nbsp;</sub>](#token) – The encoded access token.

---

### `create_refresh_token`

**Type:**  `Function`

**Description:**  
Creates a refresh token with the given payload and expiration time.

**Arguments:**  
- `data: dict` – The payload data to include in the token.  
- `expires_delta: timedelta` – The time duration after which the token will expire.

**Returns:**  
- `Token` [<sub>(ref)&nbsp;</sub>](#token) – The encoded refresh token.

---

### `get_user_tokens`

**Type:**  `Function`

**Description:**  
Generates both access and refresh tokens for a given user.

**Arguments:**  
- `user: AnyUser` [<sub>(ref)&nbsp;</sub>](#anyuser) – The user for whom the tokens are being created.

**Returns:**  
- `Tokens` [<sub>(ref)&nbsp;</sub>](#tokens) – An object containing `access_token` and `refresh_token`.

---

### `is_token_of_type`

**Type:**  `Function`

**Description:**  
Checks whether a JWT payload corresponds to a specific token type.

**Arguments:**  
- `payload: dict` – The decoded JWT payload.  
- `token_type: TokenTypes` [<sub>(ref)&nbsp;</sub>](#tokentypes) – The type to check against (e.g., access, refresh).

**Returns:**  
- `bool` – `True` if the payload matches the token type, otherwise `False`.

---

### `is_access_token`

**Type:**  `Function`

**Description:**  
Determines whether a JWT payload is an access token.

**Arguments:**  
- `payload: dict` – The decoded JWT payload.

**Returns:**  
- `bool` – `True` if the payload is an access token, otherwise `False`.

---

### `is_refresh_token`

**Type:**  `Function`

**Description:**  
Determines whether a JWT payload is a refresh token.

**Arguments:**  
- `payload: dict` – The decoded JWT payload.

**Returns:**  
- `bool` – `True` if the payload is a refresh token, otherwise `False`.

---

### `DependsOnAdministrativeAuthentication`

**Type:**  `Annotated Type`

**Description:**  
Dependency annotation for FastAPI routes that require administrator authentication.

**Returns:**  
`Administrator` [<sub>(ref)&nbsp;</sub>](#administrator) – The authenticated administrator object.

**Raises:**  
- `HTTPException` – If the user is not an administrator or token validation fails.

---

### `DependsOnAuthentication`

**Type:**  `Annotated Type`

**Description:**  
Dependency annotation for FastAPI routes that require user authentication.

**Returns:**  
`AnyUser` [<sub>(ref)&nbsp;</sub>](#anyuser) – The authenticated user object.

**Raises:**  
- `CredentialsException` – If token validation fails.

---

### `DependsOnRefreshToken`

**Type:**  `Annotated Type`

**Description:**  
Dependency annotation for FastAPI routes that require a valid refresh token.

**Returns:**  
`AnyUser` [<sub>(ref)&nbsp;</sub>](#anyuser) – The authenticated user object associated with the refresh token.

**Raises:**  
- `CredentialsException` – If token validation fails. 

---
</details>



