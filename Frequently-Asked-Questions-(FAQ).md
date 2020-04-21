## What is Shard Cache?
Shard Cache aims to provide an easy-to-use caching API for storing and restoring interconnected models. This is achieved by using GUIDs to uniquely identify objects regardless of their type. All objects are then stored in only one dimension. Object references are stored as the referenced object's GUID only and can be automatically resolved by the Shard Cache API by calling a special fetch method that retrieves the object associated with the provided GUID from the one-dimensional cache object.

## What is Shard Cache not?
Shard Cache provides a layer of abstraction to caching that works well to store large amounts of interconnected models / objects. However, it doesn't provide (and doesn't aim to provide) the underlying caching mechanisms like storing and retrieving the cache object itself from disk, database or memory. Shard Cache keeps it's own in-memory cache, but this has nothing to do with memory caching solutions like memcached or redis server.
Shard Cache provides a simple interface you can use to wrap your underlying caching mechanism of choice so it can be used by Shard Cache.

## What happens if an object that's referenced using a GUID doesn't exist in the cache?
The reference resolution method takes care of this by first checking whether or not the referenced object exists. If a matching GUID is found but the value for this GUID is `null`, the resolver will pass that back to the calling method. If the reference isn't found at all, the resolver will automatically stat your data layer (with a callback method that you can define) to check whether or not the referenced object exists. If it does, it requests this specific object from your data access layer (e.g. a repository class) and adds it to the cache. The now cached object will be passed back to the caller. If the data layer stat could not find the requested object, `null` is stored in the cache to speed up consecutive calls.

## Will changes to my models be reflected in the cache?
Yes, to an extent. The in-memory caching just works with your regular models, so everything you change there is automatically also changed in the cache. You must, however, manually call Shard Cache's `save` method to make sure the changes persist in the underlying caching solution. You can choose to  either do this within your models' setter methods every time a change is made (increases I/O usage) or you can choose to do this in an independent `save`-method within your models that, then, must be called manually every time you're done modifying your model (more error prone but lighter on I/O resources).

## Will there be an underlying caching mechanism in the future
Probably not. Maybe a simple fallback, but this is neither what the framework would excel at, nor what it aims to be. It is meant purely as an easy abstraction for caching large amounts of interconnected objects.

## Can I purge/rebuild the cache
Yes.

## What's with the name?
Boh. (If you don't know what this means, you haven't watched Spider-Man: Far from Home.)

## How much does it cost?
Not a thing. Just attribute any usage of the library publicly within your application of fork.

## Can I fork this library
Feel free to. Make sure to attribute the original library within your fork.

## Can I use this library in my (commercial) application
Totally. Make sure to attribute use of the library publicly.

## Is there documentation for this library
Not at the moment, but the code should be easy enough to understand. If you're having trouble, write a ticket on GitHub.
I plan on including documentation, but I am currently short on time. Sorry.

## How do I use the library?
Install composer into your project and run `composer require linzbauer/shard-cache`. Make sure to include the `./vendor/autoload.php` file before any use of the library. All classes and interfaces are namespaced unter `Linzbauer\ShardCache`. Source code can be accessed on GitHub if you need to see what classes, interfaces, methods, etc. are available. Also, check out the library on packagist for more information on how to use it in your project: https://packagist.org/packages/linzbauer/shard-cache