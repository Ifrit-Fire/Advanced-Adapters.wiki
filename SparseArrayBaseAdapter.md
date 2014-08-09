The SparseArrayBaseAdapter is designed to a flexible and customizable solution for those needing to use a [SparseArray](http://developer.android.com/reference/android/util/SparseArray.html) with an adapter. The approach used with is to be a general use case for many situations, especially those focused on filtering capabilities. It's intended to provide the exact capabilities seen with a standard array backed adapter but still confined to the capabilities of the SparseArray. If filtering is not required, it's highly recommended to instead use the [SimpleSparseArrayAdapter](https://github.com/JaySoyer/Advanced-Adapters/wiki/SimpleSparseArrayBaseAdapter).


### Overview
- [Filtering](https://github.com/JaySoyer/Advanced-Adapters/wiki/SparseArrayBaseAdapter#filtering)
- [API Mapping](https://github.com/JaySoyer/Advanced-Adapters/wiki/SparseArrayBaseAdapter#api-mapping)

### Filtering
Using the Advanced-Adapters custom filtering logic, none of the filtering issues seen with Android's adapters will be experienced; You can read more about that [here](https://github.com/JaySoyer/Advanced-Adapters/wiki/Android's-ArrayAdapter-Issues). SparseArrayBaseAdapter follows an active filtering design. Meaning, if you add a new item to a filtered adapter, it will be passed through the filter and displayed to the screen accordingly. Same applies for any changes to the underlying data. It accomplishes this by just re-performing the previous filter request.

### API Mapping
Mapping the SparseArray methods to an adapter proved a bit tricky. I wanted to keep the naming as identical as possible, but on the flip side, I wanted to keep the naming inline with most other adapters. This caused a conundrum.  The [BaseAdapter](http://developer.android.com/reference/android/widget/BaseAdapter.html) class requires you to implement a `getItem(int position)` and a `getItemId(int position)` method. Mapping the position to a SparseArray's index is a no brainer, just as is mapping an adapter's item id to a SparseArray's key.  Unfortunately this mapping brings up a problem.  How do I represent adapter methods which utilize an `int` id _(key)_ over methods which use an `int` position _(index)_?

The SparseArray assumes any `int` parameter is a key unless the method name ends with //"At"//, then it's an index. While that works for the data structure //(though I'm not a fan of it)// it doesn't work for an adapter. Instead the adapter flips that logic around.  Any `int` parameter is considered a position //(index)// unless the method name ends with //"WithId"//, then it's assumed to be an id //(key)//.  In the end this radically changed the method names between both data structure and adapter.  Though this will no doubt confuse many, I feel it's the best approach that also caused the least amount of confusion.

Check out [here](https://github.com/JaySoyer/Advanced-Adapters/wiki/API-Mapping-Table) for a quick table reference showing which SparseArray methods map to which adapter methods.