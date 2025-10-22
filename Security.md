ChiRhos is a highly secured system, and all API calls are authorized using machine-to-machine tokens. These tokens will identify which ChiRhos 'tenant' will be allocated to the call.

Once the connection is established, that token gives access to all functions within the tenant (and hence all silos in that tenant too). However, it might be that ACLs need to be used for user access. An ACL can assign permissions to users or roles. You can use whatever permissions you want on an ACL, but there are five special permissions that are 'recognised' from within ChiRhos:

* create
  * When you try and create an item, all the relationships of it's parents will be checked to see if the given user/roles have create permissions. If not, an error will be thrown. This does not apply to bulk loads as this is an administrative function.
* read
* update
* delete
* admin
  * Provides administrative access to an item, e.g. history and setting ACLs.

Note that for these to be recognised by ChiRhos, these permissions need to be set as above, in lowercase. If you want to use your own permissions with the same name, simply capitalise it differently (e.g. 'Update' instead of 'update')

To apply the ACL, the HTTP header for the call takes the following parameters:
* userId
  * This *mandatory* parameter is the user ID of the user for which the ACL will be checked. Note that this is not the same user as the machine-to-machine token but a user ID that is passed in purely for the purposes of security and logging. It is required but not checked for validity as this value is important to you and not to ChiRhos. In the case where you are not sending real user IDs you can set this to any value, e.g 'system'
* roleIds
  * A comma-delimited list of roles for the user for which the ACL will be checked.

For the calls that read and manipulate items, you can pass in the option query string parameter 'bypassSecurity'. When set to true, the ACLs will be ignored. The userId still needs to be passed in for logging purposes, but it will not be used to check ACLs.

Although the same user ID and role IDs can be passed in to different silos, the ACLs declared are _per silo_. That means that the access rights in one silo have no bearing on any data in another silo.

## Inherited Permissions

When setting an ACL, you can set a boolean flag 'useAclForChildren' to specify that this item should pass it's permissions to all of it's children (via relationships). Note that these permissions are additive. In other words, if an item allows read and create for a user and a child allows read and update, then the effective permissions will be read, create and update.

## Inferred Read

Sometimes you may want to allow a child/descendant item to allow read on a parent item. For example, you might have an organisation with different departments. If you add read permission to the department you can read it, but not the parent organisation. Enabling inferred read on the ACL on the parent item will allow anyone to read it who has read permission to one of it's child/descendant items.

Note that inferred read will only give read permissions to the parent, and not other children. In order words, in the example given if you had read permission to a department and inferred read to the parent then you would not get inferred read to the other departments.

