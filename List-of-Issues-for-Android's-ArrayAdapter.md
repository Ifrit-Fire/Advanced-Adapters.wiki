## Android's ArrayAdapter Issues

### Copy Constructor
- Instantiating with a List makes a direct reference assignment. Externally manipulating the List directly affects the adapter. However when a filter is a applied, a new shallow copy is created...effectively changing the behavior of externally modifying the List.
- [73259](https://code.google.com/p/android/issues/detail?id=73259) - Instantiating with a List makes a direct reference assignment which means you can create an ArrayAdapter backed by a LinkedList.
 

### Filtering
Almost all the observed issues revolve around the filtering. The issues were reported twice (_with the first one closed for being old_).  They remain unresolved:

- [9666](https://code.google.com/p/android/issues/detail?id=9666) - Removing Items Fails After Filter
- [69179](https://code.google.com/p/android/issues/detail?id=69179) - Removing Items Fails After Filter

Filter the adapter and the following actions will all fail:
- `add()`
- `addAll()`
- `clear()`
- `insert()`
- `sort()`

### Saving State
There are complications in dealing with persisting the data for `onSavedInstanceState()`. If a filter is applied, there's no easy way to obtain the unfiltered list in order to save into a bundle. You could manually perform an empty search first, but good luck getting the timing of the `FilterListener` and `onSavedInstanceState()` invocation. 