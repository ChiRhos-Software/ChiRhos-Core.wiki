Assets in ChiRhos are simple binary files. An asset will always 'belong' to an item that is stored and will use the security settings of that item (ACLs etc.). One item can 'own' multiple assets with different tags, and each tag can be used more than once.

In the simplest use case, an asset that requires no metadata can be stored directly against the item it relates to. For example, a profile image could be stored directly against a profile item.

In a more complex use case, an asset that requires metadata (such as dimensions or a copyright text) can be stored against it's own item type, e.g. image. That can then be related to an item using a relationship.

Note that all calls on an asset (creating/retrieving/deleting) use the security ACL of the item it is attached to.

## Creating assets

You can attach an asset to an item by calling:

**PUT** /api/v{version}/asset/{type}/{id}

You need to pass a Form with a field called 'file' which contains the file itself. Only send one file in this field. Sending more than one file in this field may cause an error, or ChiRhos may ignore the other files.

If you want to tag the asset, you can pass a comma-delimited set of tags in the 'tags' header.

## Getting lists of assets

You can list all the assets for all tags for an item by calling:

**GET** /api/v{version}/asset/list/{type}/{id}

If you want to get assets for a specific tag, call:

**GET** /api/v{version}/asset/list/{type}/{id}/{tag}

## Getting an asset stream

To read an asset itself, call:

**GET** /api/v{version}/asset/{type}/{id}/{assetName}

This will return a file that can be directly used or downloaded. As this is not a 'public' URL, to make this asset available you would need to re-stream this binary file on an open endpoint if you wanted the public to be able to view it.

## Deleting an asset

You can delete an asset by calling:

**DELETE** /api/v{version}/asset/{type}/{id}/{assetName}

Note that this will expire the asset, however it is versioned - just as any item is - but will duplicate it as a 'deleted' version and will still use the storage allocated to it. Deleting an asset will therefore _increase the storage used_. If you do not need to delete an asset, it is recommended not to.




