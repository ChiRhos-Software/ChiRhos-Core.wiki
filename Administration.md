There are times when there is a need to manage the access or state of a silo. There are various administrative options available for this purpose. These calls can only be made when using a valid Silo Pass Key or when using Direct Authentication with a Silo Administrator.

## Getting Silos

If using a dedicated tenant, silos can be retrieved with:

**GET** /api/v{version}/schema/silo/list

## Read-only

A silo can be put into a read-only mode. Data can still be read, but nothing can be added or updated (items or assets). The call to use for this is:

**PUT** /api/v{version}/state/readonly

The silo can then be made writable again as required by calling:

**PUT** /api/v{version}/state/writable

### State retrieval

To get the current state of a silo, call:

**GET** /api/v{version}/state

## Caches

Although the cache state is managed internally in ChiRhos, there may be cases where you want to ensure the caching is flushed. An endpoint is provided for this purpose:

**PUT** /api/v{version}/state/clearcache

## Wiping a Silo

A silo can have it's data entirely wiped. *This is an irreversible action.* To action this:

**DELETE** /api/v{version}/schema/silo

This will return a code which needs to be passed back into the same endpoint to confirm.

