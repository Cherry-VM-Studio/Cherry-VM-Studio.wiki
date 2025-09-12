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
<img width="500" height="700" alt="Modules hierarchy diagram" align="right" src="https://github.com/user-attachments/assets/0e33f6ee-bd10-4629-adbf-d50e5cca37a5" />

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

## Authentication Module
_This module is responsible for providing authentication to the application. It exports various functions for verifying and hashing credentials, as well as validating and generating access tokens._

### `validate_user_token`

**Type:**  `Function`

**Description:**  

Validates a user token to ensure it matches the expected type and is not expired.

**Arguments:**  
- `token: Token` – The token object to validate.  
- `token_type: TokenTypes` – The type of token expected (e.g., access, refresh).

**Returns:**  
`AnyUser` – The authenticated user object if the token is valid.

**Raises:**  
- `InvalidTokenError` – If the token didn't match the expected type.  
- `CredentialsException` – If the token is expired or invalid.





