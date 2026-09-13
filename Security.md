ChiRhos is a highly secured system, and all API calls are authorized using machine-to-machine tokens (unless using Direct Authentication mode, see [Authentication](Authentication)). These tokens will identify which ChiRhos 'tenant' will be allocated to the call.

Once the connection is established, that token gives access to all functions within the tenant (and hence all silos in that tenant too).

## Silo Pass Keys

For subscriptions that have a dedicated tenant (such as Basic, Standard and Enterprise), you will receive *two* sets of tenant credentials. One (the 'Silo Administrator') will give access to all silos. For the other set of credentials, and for subscriptions that share tenant credentials (such as Free and Sandbox), a Silo Pass Key is required on every request. This will give access to the given silo. This Pass Key is sent as a HTTP header called 'passkey'. When you first create a Silo, a _Master Pass Key_ is issued. This has the ability to issue and revoke other Pass Keys for that silo.

**PUT** /api/v{version}/schema/silo

**Do not lose your Master Pass Key for silos in a shared tenant as it cannot be retrieved and your data may be no longer accessible!**

When you have a Master Pass Key you can create other Master Pass Keys and also standard Pass Keys. A standard Pass Key can be used for everything except viewing and revoking Pass Keys. It is recommended to create these and distribute them rather than a Master Pass Key, so that they can be revoked as needed.

Pass Keys can be created with:

**PUT** /api/v{version}/schema/silo/passkey

They can be revoked with:

**DELETE** /api/v{version}/schema/silo/passkey/{passKey}

To retrieve the list of Pass Keys on a silo, call:

**GET** /api/v{version}/schema/silo/passkey

If the pass keys are listed for a silo by the Silo Administrator credentials on a dedicated tenant or with a Master Pass Key, all Pass Keys are returned for that silo. If this call is made with a standard Pass Key then only the current Pass Key is validated and returned.

It should be noted that the use of Pass Keys on a Silo with a shared tenant is not as secure as the client id/secret pairing on a dedicated tenant token, and ChiRhos do not guarantee the security of data stored using Pass Keys. For a fully secure experience, it is recommended to upgrade to a tenant-based subscription.

When using a dedicated tenant, the primary security is using the client id/secret pairing and the Pass Keys for silos can be used as a double-layer of security when using the secondary client id/secret. Note that it is _not_ recommended to distribute the Silo Administrator client id/secret and rather to distribute the secondary client id/secret where possible, as this will ensure the Master Pass Keys are necessary to manipulate silo Pass Keys.

## Reminders

If an administrator forgets their Pass Keys, they can call:

**PUT** /api/v{version}/schema/silo/passkey/reminder

If the provided email address matches one in ChiRhos, then any Pass Keys created by that email address will be emailed to it.

## Permissions and ACLs

It might be that ACLs need to be used for user access. An ACL can assign permissions to users or roles. You can use whatever permissions you want on an ACL, but there are five special permissions that are 'recognised' from within ChiRhos:

* create
  * When you try and create an item, all the relationships of it's parents will be checked to see if the given user/roles have create permissions. If not, an error will be thrown. This does not apply to bulk loads as this is an administrative function.
* read
* update
* delete
* admin
  * Provides administrative access to an item, e.g. history and setting ACLs.

Note that for these to be recognised by ChiRhos, these permissions need to be set as above, in lowercase. If you want to use your own permissions with the same name, simply capitalise it differently (e.g. 'Update' instead of 'update')

To apply an ACL to an item, you can call:

**PUT** /api/v{version}/security/acl/{type}/{id}

To retrieve the ACL details for an item, you can add the 'includeMetadata=true' pair to the query string of any retrieval call.

For any subsequent calls you make to data that has been secured, the HTTP header for the call takes the following parameters:
* userId
  * This *mandatory* parameter is the user ID of the user for which the ACL will be checked. Note that this is not the same user as the machine-to-machine token but a user ID that is passed in purely for the purposes of security and logging. It is required but not checked for validity as this value is important to you and not to ChiRhos. In the case where you are not sending real user IDs you can set this to any value, e.g 'system'
* roleIds
  * A comma-delimited list of roles for the user for which the ACL will be checked.

For the calls that read and manipulate items, you can pass in the option query string parameter 'bypassSecurity'. When set to true, the ACLs will be ignored. The userId still needs to be passed in for logging purposes, but it will not be used to check ACLs.

Although the same user ID and role IDs can be passed in to different silos, the ACLs declared are _per silo_. That means that the access rights in one silo have no bearing on any data in another silo.

### Type ACLs

You may want to set an ACL on a whole type. This will grant users/roles the given permissions to ALL items of that particular type. To set this, call:

**PUT** /api/v{version}/security/acl/{type}

Existing type ACLs can be retrieved with:

**GET** /api/v{version}/security/acl/{type}

## Inherited Permissions

When setting an ACL, you can set a boolean flag 'useAclForChildren' to specify that this item should pass it's permissions to all of it's children (via relationships). Note that these permissions are additive. In other words, if an item allows read and create for a user and a child allows read and update, then the effective permissions will be read, create and update.

## Inferred Read

Sometimes you may want to allow a child/descendant item to allow read on a parent item. For example, you might have an organisation with different departments. If you add read permission to the department you can read it, but not the parent organisation. Enabling inferred read on the ACL on the parent item will allow anyone to read it who has read permission to one of it's child/descendant items.

To enable this, set the boolean flag 'allowInferredRead' on an item's ACL. When that item is retrieved, ChiRhos will check to see if any of the descendants of that item would allow read access.

Note that inferred read will only give read permissions to the parent, and not other children. In order words, in the example given if you had read permission to a department and inferred read to the parent then you would not get inferred read to the other departments.

