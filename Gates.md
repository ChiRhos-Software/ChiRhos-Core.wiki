Although all data in ChiRhos is access controlled, there are cases where you may want to block content. The item itself is still returned, but all (or some) of it's properties are wiped (other than metadata). This could be for many reasons, such as:

* To temporarily block all content retrieved.
* To block a particular item for regulatory reasons.
* To block items that were accidentally allowed for a user to see.
  * This edge case is interesting because even if you correct the access rights, a user could go 'back in time' to still see the data. After all, they could see it at that point that they were allowed to. This is by design and correct, because for auditing reasons it should be clear what they could see at a point in time. However, the actual data may be sensitive and it might need to be blocked. A gate can be used to ensure that even though the data is _technically_ there, the actual data itself is wiped.

## Creating Gates

To create a gate, use the call:

**PUT** /api/v{version}/security/gate/item

A gate can be created for:

* Everything in a silo
  * Omit the gated type and gated id in the gate
* Everything of a type
  * Include the gated type but omit the gated id in the gate
* Just one item
  * Include the gated type and gated id in the gate

A gate can optionally also be time-bound. For example, you could block everything of a type just for a specified time period. 

## Retrieving Gates

Gates of the different levels (silo, type, id) can be retrieved with the following calls:

**GET** /api/v{version}/security/gate/item

**GET** /api/v{version}/security/gate/item/{type}

**GET** /api/v{version}/security/gate/item/{type}/{id}

## Gate history

For auditing, you can get the history of a gate by calling:

**GET** /api/v{version}/security/gate/history/{gateId}

The gate ID can be retrieved by using the calls in the 'Retrieving Gates' section above.

## Deleting a gate

A gate can be deleted by calling:

**DELETE** /api/v{version}/security/gate/item/{gateId}

The gate ID can be retrieved by using the calls in the 'Retrieving Gates' section above.

## Bypassing Gates

All data that is gated is by default blocked. However, it may be necessary for some users to still see the gated data. For that reason, gated data has a permit list for users and roles. Any users on those lists will bypass the gate. Note that the *ACL*s are still applied. If a user cannot see the data at all, they cannot see it even if they are on a permit list for the gate. They must be able to read the item and be allowed through the gate.

## Selective Gates

If only certain paths are to be blocked (for example, personally identifiable information or sensitive data) then these can be blocked by specifying Paths on a gate. These are slash-delimited case-sensitive paths which, if present, will be removed from the returned data. Note that putting NO paths on a gate then treats that gate as a 'remove all'.