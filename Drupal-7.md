# MongoDB for Drupal 7

The 7.x version of the suite is to this day (2018-09) the most popular by far, and also currently the richest of all, feature-wise. Like 8.x-2.x, it includes a base (driver) module and logger submodule, but it also includes much more.

It is production-proven in hundreds of larger Drupal 7 sites, most famously https://whitehouse.gov and https://examiner.com


## Extra supported components

* A cache plugin, complete with server-side expiration
* A queue plugin
* A path plugin. Production experience since 2015 show that enabling it may reduce the SQL load by up to 30% on complex sites, but the patch is still being improved on [Issue #2538542](https://www.drupal.org/project/mongodb/issues/2538542)

## Unsupported components

* A session backend
* A Field API field storage implementation, allowing extremely fast access to entity fields and greatly reducing the SQL load. Used for years by Examiner.com and other big media sites. Known to have unfixed bugs, though.
* A specialized blocks implementation, close to the core blocks, but not entirely identical.

## Requirements

* PHP 5.4.5 to 5.6.x with the <code>mongo</code> extension. Compatible with PHP 7 using the alcaeus adapter, see [#2644482](https://www.drupal.org/project/mongodb/issues/2644482).
* MongoDB 3.0 to 3.6.x

## Related projects for Drupal 7.x

* [EntityFieldQuery Views Backend](http://drupal.org/project/efq_views) provides Views EFQ integration.
* [MongoDB DBTNG](http://drupal.org/project/mongodb_dbtng) is a proof of concept implementation for MongoDB used through the Drupal core SQL API.

## Resources

* A [tutorial on Drupal 7 with MongoDB](http://spf13.com/post/getting-started-with-drupal-and-mongodb/) by Go developer Steve Francia, of [Hugo](https://gohugo.io/) fame.
* A [technical presentation on MongoDB use for whitehouse.gov](https://www.slideshare.net/ForestMars/mongo-drupal) by Forest Mars