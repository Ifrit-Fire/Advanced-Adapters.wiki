## The SimpleArrayBaseAdapter

The SimpleArrayBaseAdapter is a slightly trimmed down version of the ArrayBaseAdapter with some of the more "for your convenience" methods stripped out. As a result it's almost 50% smaller, even though it adds support for insertion. It's been designed to be an alternative to Android's ArrayAdapter in certain situations.  If filter is required, it's highly recommended to instead use the [ArrayBaseAdapter](https://github.com/JaySoyer/Advanced-Adapters/wiki/ArrayBaseAdapter).

### Overview
- [Filtering](https://github.com/JaySoyer/Advanced-Adapters/wiki/SimpleArrayBaseAdapter#filtering)
- [API Differences](https://github.com/JaySoyer/Advanced-Adapters/wiki/SimpleArrayBaseAdapter#api-differences)
- [NotifyDataSetChanged](https://github.com/JaySoyer/Advanced-Adapters/wiki/SimpleArrayBaseAdapter#notifydatasetchanged)
- [Layout Convenience](https://github.com/JaySoyer/Advanced-Adapters/wiki/SimpleArrayBaseAdapter#layout-convenience)
- [Code Example](https://github.com/JaySoyer/Advanced-Adapters/wiki/SimpleArrayBaseAdapter#code-example)

### Filtering
SimpleArrayBaseAdapter does not support filtering. The biggest benefit from this is having no synchronized blocks. Depending on one's use case, this may provide a performance gain.

### API Differences
[Table Comparison](https://github.com/JaySoyer/Advanced-Adapters/wiki/API-Table-Comparison)

As you can see the SimpleArrayBaseAdapter adds support for several more of the ArrayList API method calls. The `setList()` method was not included as it's more of a convenience method more then a standard setter. The same behavior can be achieved by doing the following:
- setNotifyDataSetChanged(false)
- clear()
- addAll()
- notifyDataSetChanged()

### NotifyDataSetChanged
SimpleArrayBaseAdapter tries to be a little smarter when it comes to invoking `notifyDataSetChanged()`. Many of the List interface methods return a boolean indicating if the List was actually modified or not. Why not take advantage of that? Where possible, only when the underlying ArrayList is actually modified, will the adapter signal a data set change.

### Layout Convenience
While grabbing the LayoutInflater for a given context is pretty trivial, it's amazing how big a difference it makes when you receive it in the `getView()` and `getDropDownView()` methods.

### Code Example
```java
public class MovieAdapter extends SimpleArrayBaseAdapter<MovieItem> {
	MovieAdapter(Context activity) {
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
}
```