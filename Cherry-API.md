Cherry API is a core component of the CVMS Stack, serving as an intermediate layer that bridges the frontend with low-level backend solutions. It provides the web application with HTML and WebSocket endpoints, enabling secure and streamlined data transfer.

### Table of Contents
- [Technologies used](#Technologies)
- [Structure](#Structure)
- [Documentation](#Documentation)

## Technologies
The API is built upon the FastAPI Python Library. Its other main dependencies include, but are not limited to:
- Libvirt Virtualization API - enabling direct interaction with virtual machines.
- Psycopg - responsible for connecting with the [CVMS' PostgreSQL Database](PostgreSQL-Database).

## Structure
Cherry API structure's major principle is the seperation of modules. The FastAPI app object only directly references the high-level modules, which include:
- the `requests` module and the `websockets` module - both defining the App's endpoints.
- the `exceptions` module - modifying the App's exception handlers.

Above high-levels modules reference their low-level counterparts as presented on the graphic.<br/><br/>
**To maintain code clarity as the API grows, modules of the same hierarchy must not reference each other.**
> For example, functions in the `users` module should not verify whether a user is logged in, as this responsibility belongs to the `authentication` module. Such checks should instead be performed at a higher level.

## Documentation