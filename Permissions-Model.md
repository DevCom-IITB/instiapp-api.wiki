# Permissions Model

## Introduction
Permissions are implemented using roles. Each role is granted certain permissions and multiple users may satisfy a role, and a user may satisfy multiple roles.

For example, the role `WnCC Convener` may be satisfied by five people, and the role would be granted permission to create events for WnCC.

## Role
There are two types of roles:
1. Body Role - A role that directly grants permissions to a body. These include:
    1. `AddE` - Add an event for the body
    2. `UpdE` - Update an event for the body. This permission is required to associate an existing event with the body.
    3. `DelE` - Delete an event which is associated with the body.
    4. `UpdB` - Update the body's details.
    5. `Role` - Create, update and delete roles for the body.
    
    If the bodies associated with an event is being edited, the user must have the appropriate permissions to delete events for the bodies dissociating and add-event and update permissions for the new bodies to be associated.