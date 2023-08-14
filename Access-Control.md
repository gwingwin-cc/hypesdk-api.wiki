## Authentication
<img width="884" alt="Untitled (1)" src="https://github.com/gwingwin-cc/hypesdk-api/assets/8456865/a5f78932-8bcf-4bc2-8f79-41da6ba60d75">


## Permission
HypeSDK access control is base on Permission has 2 type.

Core permission is preset permission it cannot delete, Use to check access control for main SDk function.

Normal permission is permission to use in Form/Application/API that create in this project.

Permission effect in client UI for control how to present UI to user and effect in API for checking permission to execute function example to store data.

## Core permission
1. Administrator Access
2. Permission Management
3. User Management
4. Role Management
5. Form Management
6. API Management

HypeSDK provide a lot of basic feature that use to development application or platform eg. User, Access control, RestAPI and UI.

This application have to part for running fist is API Instance by using NestJS(NodeJS) to control logic and connect with datasource by using MariaDB add the second is Frontend instance by using React both are base on container image.

## Role
Role is group of permission represent in real world example person A is Account Manager the role is Account Manager has permission.
* open_account_form
* open_account_report
person A that attach Account Manage role in this project can do (API/FORM/APP) that assign at least one open_account_form or open_account_report.

One user can have multiple role example Account Manager can have role Human Resource Manager this will make user has permission of Human Resource Manager too.