Assets in ChiRhos are simple binary files. An asset will always 'belong' to an item that is stored and will use the security settings of that item (ACLs etc.). One item can 'own' multiple assets with different tags, and each tag can be used more than once.

In the simplest use case, an asset that requires no metadata can be stored directly against the item it relates to. For example, a profile image could be stored directly against a profile item.

In a more complex use case, an asset that requires metadata (such as dimensions or a copyright text) can be stored against it's own item type, e.g. image. That can then be related to an item using a relationship.
