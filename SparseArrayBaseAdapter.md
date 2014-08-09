The SparseArrayBaseAdapter is designed to a flexible and customizable solution for those needing to use a [SparseArray](http://developer.android.com/reference/android/util/SparseArray.html) with an adapter. The approach used with is to be a general use case for many situations, especially those focused on filtering capabilities. It's intended to provide the exact capabilities seen with a standard array backed adapter but still confined to the capabilities of the SparseArray. If filtering is not required, it's highly recommended to instead use the [SimpleSparseArrayAdapter](https://github.com/JaySoyer/Advanced-Adapters/wiki/SimpleSparseArrayBaseAdapter).


### Overview
- [Filtering](https://github.com/JaySoyer/Advanced-Adapters/wiki/SparseArrayBaseAdapter#filtering)
- [API Mapping](https://github.com/JaySoyer/Advanced-Adapters/wiki/SparseArrayBaseAdapter#api-mapping)
- [Performance](https://github.com/JaySoyer/Advanced-Adapters/wiki/SparseArrayBaseAdapter#performance)
- [Layout Convenience](https://github.com/JaySoyer/Advanced-Adapters/wiki/SparseArrayBaseAdapter#layout-convenience)
- [Code Example](https://github.com/JaySoyer/Advanced-Adapters/wiki/SparseArrayBaseAdapter#code-example)

### Filtering
Using the Advanced-Adapters custom filtering logic, none of the filtering issues seen with Android's adapters will be experienced; You can read more about that [here](https://github.com/JaySoyer/Advanced-Adapters/wiki/Android's-ArrayAdapter-Issues). SparseArrayBaseAdapter follows an active filtering design. Meaning, if you add a new item to a filtered adapter, it will be passed through the filter and displayed to the screen accordingly. Same applies for any changes to the underlying data. It accomplishes this by just re-performing the previous filter request.

### API Mapping
Mapping the SparseArray methods to an adapter proved a bit tricky. I wanted to keep the naming as identical as possible, but on the flip side, I wanted to keep the naming inline with most other adapters. This caused a conundrum.  The [BaseAdapter](http://developer.android.com/reference/android/widget/BaseAdapter.html) class requires you to implement a `getItem(int position)` and a `getItemId(int position)` method. Mapping the position to a SparseArray's index is a no brainer, just as is mapping an adapter's item id to a SparseArray's key.  Unfortunately this mapping brings up a problem.  How do I represent adapter methods which utilize an `int` id _(key)_ over methods which use an `int` position _(index)_?

The SparseArray assumes any `int` parameter is a key unless the method name ends with _"At"_...then it's an index. While that works for the data structure _(though I'm not a fan)_ it doesn't work for an adapter. So instead, this adapter flips that logic around.  Any `int` parameter is considered a position _(index)_ unless the method name ends with _"WithId"_...then it's assumed to be an id _(key)_.  In the end this radically changed the method names between both data structure and adapter.  Though this will no doubt confuse many, I feel it's the best approach that would also cause the least amount of confusion.

Check [here](https://github.com/JaySoyer/Advanced-Adapters/wiki/API-Mapping-Table) for a quick table reference showing which SparseArray methods map to which adapter methods.

### Performance
The [ArrayList](http://developer.android.com/reference/java/util/ArrayList.html) is the preferred backing for adapters because it provides constant time performance for many of the common adapter operations. Unfortunately this is not entirely the case with a SparseArray. It's important to know the big O performances for a SparseArray and how that carries over with this adapter.

Generally, any method requiring an `int` position will perform in amortize constant time.  This is especially true with `getItem()` so there should be little concern when implementing the `getView()` method, however be careful when using `put()` and `remove()`.  Normally a constant time operation, if the adapter is filtered it'll perform much worse _(O(n log n))_ because it must first get the key in the filtered list.  Then it needs to search for the index of that key in the unfiltered list in order to finally do the `put()` and `remove()`.

Otherwise, all mutations using an `int` id _(key)_ will require a binary search which could pose some performance problems. I'm not saying to avoid those methods, but to just be aware of it.   

### Layout Convenience
While grabbing the [LayoutInflater](http://developer.android.com/reference/android/view/LayoutInflater.html) for a given context is pretty trivial, it's amazing how big a difference it makes when you receive it in the `getView()` and `getDropDownView()` methods.

### Code Example
```java
class MovieAdapter extends SparseArrayBaseAdapter<MovieItem> {
	public MovieAdapter(Context activity) {
		super(activity);
	}

	@Override
	public View getView(LayoutInflater inflater, int position, View convertView, ViewGroup parent) {
		if (convertView == null) {
			//Inflate your view
		}

		//Fill your view with data
		return convertView;
	}

	//Easily customize your filtered results here.  Too easy!
	@Override
	protected boolean isFilteredBy(int keyId, MovieItem item, CharSequence constraint) {
		return item.title.toLowerCase(Locale.US).contains(constraint.toString().toLowerCase(Locale.US));
	}
}
```