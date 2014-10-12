The following shows how a SparseArray data structure's API is mapped to it's equivalently backed adapter. Note, only non-obvious are shown. Eg, showing `size()` maps to `count()` will not be listed.

SparseArray|(NF)SparseAdapter|
---|:-:|
append()|appendWithId()|
delete()|removeWithId()|
get()|getItemWithId()|
indexOfKey()|getPosition()|
indexOfValue()|getPosition()|
keyAt()|getItemId()|
put()|putWithId()|
remove()|removeWithId()|
removeAt()|remove()|
removeAtRange()|Not Supported|
setValueAt()|put()|
valueAt()|getItem()|