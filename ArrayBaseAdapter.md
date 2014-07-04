## The ArrayBaseAdapter

The ArrayBaseAdapter is designed to be more flexible then Android's ArrayAdapter and was created to be it's direct replacement. The approach used with the ArrayBaseAdapter is to be a general use case for many situations, especially those focused on filtering capabilities. If filtering is not required, it's highly recommended to instead use the [SimpleArrayBaseAdapter](https://github.com/JaySoyer/Advanced-Adapters/wiki/SimpleArrayBaseAdapter).

Lets break down on the differences in detail:

### API Differences
Following are List API differences:

Methods|ArrayAdapter|ArrayBaseAdapter|SimpleArrayBaseAdapter
---|:-:|:-:|:-:
contains()| |x|x
containsAll()| |x|x
insert()|x| |x
insertAll()| | |x
removeAll()| |x|x
retainAll()| |x|x
update()| |x|x

Following are additional method changes:

Methods|ArrayAdapter|ArrayBaseAdapter|SimpleArrayBaseAdapter
---|:-:|:-:|:-:
getFilteredList()| |x| 
getList()| |x|x
setList()| |x| 
isFilteredBy()| |x| 