## API Differences
Following are the ArrayList interface backed API differences:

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