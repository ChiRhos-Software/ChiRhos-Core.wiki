Although all data in ChiRhos is access controlled, there are cases where you may want to block content. The item itself is still returned, but all it's properties are wiped (other than metadata). This could be for many reasons, such as:

* To temporarily block all content retrieved.
* To block a particular item for regulatory reasons.
* To block items that were accidentally allowed for a user to see.
  * This edge case is interesting because even if you correct the access rights, a user could go 'back in time' to still see the data. After all, they could see it at that point that they were allowed to. This is by design and correct, because for auditing reasons it should be clear what they could see at a point in time. However, the actual data may be sensitive and it might need to be blocked. A gate can be used to ensure that even though the data is _technically_ there, the actual data itself is wiped.

## Creating Gates

A gate can be created for:

* Everything in a tenant
* Everything of a type
* Just one item

A gate can optionally be time-bound. For example, you could block everything of a type just for a specified time period. 

## Bypassing Gates

All data that is gated is by default blocked. However, it may be necessary for some users to still see the gated data. For that reason, gated data has a permit list for users and roles. Any users on those lists will bypass the gate. Note that the *ACL*s are still applied. If a user cannot see the data at all, they cannot see it even if they are on a permit list for the gate. They must be able to read the item and be allowed through the gate.