The SparseArrayBaseAdapter is designed to a flexible and customizable solution for those needing to use a SparseArray with an adapter. The approach used with is to be a general use case for many situations, especially those focused on filtering capabilities. It's intended to provide the exact capabilities seen with a standard array backed adapter but still confined to the capabilities of the SparseArray. If filtering is not required, it's highly recommended to instead use the [SimpleSparseArrayAdapter](https://github.com/JaySoyer/Advanced-Adapters/wiki/SimpleSparseArrayBaseAdapter).


### Overview


### Filtering
Using our custom filtering logic, none of the filtering issues seen with Android's adapters will be experienced; You can read more about that [here](https://github.com/JaySoyer/Advanced-Adapters/wiki/Android's-ArrayAdapter-Issues). SparseArrayBaseAdapter follows an active filtering design. Meaning, if you add a new item to a filtered adapter, it will be passed through the filter and displayed to screen accordingly. Same applies for any changes to the underlying data. It accomplishes this by just re-performing the previous filter request.