Use of ChiRhos requires a subscription. There are currently five levels of subscription, split into two kinds of subscription. Each subscription will give a varying amount of:

* Bundled ChiRhos Credits
* Guaranteed items
* Guaranteed versions
* Asset storage
* Maximum asset size

Guaranteed items and guaranteed versions are multiplied to get the maximum number of versions stored. Different subscription levels give different maximum versions. For example, if there are 1,000 guaranteed items and 10 guaranteed versions that means that 10,000 items of any version can be stored. If you don't use all 10 versions for every item, you could potentially store more items (e.g. 2,000 items all with 5 versions). However, it needs to be noted that using more items than the guaranteed amount may restrict the number of versions you can store and you may get less versions that those guaranteed (and vice-versa if you have more versions that the guaranteed amount).

The different types of subscription are shown below. 

## Shared-tenant subscriptions

The *Free* and *Sandbox* subscriptions are shared-tenant subscriptions. These use a standard set of tenant credentials (client ID and secret). To work with data, you need to create a silo, which will return a Master Pass Key:

**PUT** /api/v{version}/schema/silo

Once you have successfully created a silo, you will need to pass the silo name in the 'silo' header and the Master Pass Key in the 'passkey'. You can then retrieve your subscription details by calling:

**GET** /api/v{version}/state/subscription

Note that you will need to pass the silo and passkey, as the subscription is silo-specific. For shared-tenant subscriptions, you cannot purchase additional ChiRhos Credits, items or storage, nor can you change the maximum asset size or versions. To access these features, you will need to upgrade to a tenant-based subcription.

## Tenant-based subscriptions

The *Basic*, *Standard* and *Enterprise* subscriptions are tenant-based. A dedicated set of client credentials (client ID and secret) will be provided. You can use the default silo or named silos. You do not need to use Pass Keys for silos as your tenant credentials will give you access to all silos automatically.

You can retrieve details of your subscription, including your current usage, by calling:

**GET** /api/v{version}/state/subscription

The silo header is optional. If omitted, it will return the subscription detail for all silos. If provided, it will return the statistics only for that silo. Note that the overall quotas are for *all silos*, not per-silo. For example, if the overall quota is 1,000 items and 10 silos have 100 items then the capacity will be full. Requesting the subscription for a single silo may report only 10% usage, but that is indicating _how much of the overall quota is being used by that silo_.

### Additional Capacity

For tenant-based subscriptions, you can purchase additional:

* ChiRhos Credits
* Asset storage
* Items

The versions and maximum asset size are fixed by the level of subscription.

## Per-call Credit Usage

To see the credits used by any particular ChiRhos call, check the ChiRhos-Credits header that is returned. This will contain a value showing how many ChiRhos Credits were consumed by that call.

## Detailed Credit Usage

To see the detailed credit usage for a tenant, or a specific silo, you can call:

**GET** /api/v{version}/state/usage/{year}

Or

**GET** /api/v{version}/state/usage/{year}/{month}

This will return a detailed per-day usage, showing how the credits have been consumed by different types of calls on different types.


