## The ArrayBaseAdapter

The ArrayBaseAdapter is designed to be more flexible then Android's ArrayAdapter and was created to be it's direct replacement. The approach used with the ArrayBaseAdapter is to be a general use case for many situations, especially those focused on filtering capabilities. If filtering is not required, it's highly recommended to instead use the [SimpleArrayBaseAdapter](https://github.com/JaySoyer/Advanced-Adapters/wiki/SimpleArrayBaseAdapter).

Lets break down on the differences to Android's ArrayAdapter in detail:
- [Filtering](https://github.com/JaySoyer/Advanced-Adapters/wiki/ArrayBaseAdapter#filtering)
- [API Differences](https://github.com/JaySoyer/Advanced-Adapters/wiki/ArrayBaseAdapter#api-differences)
- [NotifyDataSetChanged](https://github.com/JaySoyer/Advanced-Adapters/wiki/ArrayBaseAdapter#notifydatasetchanged)
- [Layout Convenience](https://github.com/JaySoyer/Advanced-Adapters/wiki/ArrayBaseAdapter#layout-convenience)
- [Code Example](https://github.com/JaySoyer/Advanced-Adapters/wiki/ArrayBaseAdapter#code-example)

### Filtering
First off, all the filtering issues were resolved. You can read more about that here `insert link`. The second biggest change is how to treat adapter changes while a filtering operation is in progress. ArrayBaseAdapter follows an active filtering design.  Meaning, if you add a new item to the adapter, it will be passed through the filter and displayed to screen accordingly.  Same applies for any changes to the underlying data. It accomplishes this by just re-filtering the previous filter request.

### API Differences
[Table Comparison](https://github.com/JaySoyer/Advanced-Adapters/wiki/API-Table-Comparison)

As you can see the ArrayBaseAdapter adds support for several more of the ArrayList API method calls.  What may stand out is that `insert()` was removed. Why? Well, how does one handle an insert when the adapter is being actively filtered? Put simply, there's no solid behavior on how to insert a new item while the adapter is being filtered.  Was the insert meant for the filtered list or the unfiltered list? Only the filtered list position numbers are exposed so maybe assume filtered list? But then once unfiltered...where is that item suppose to go for the unfiltered list? It gets awfully confusing.

### NotifyDataSetChanged
ArrayBaseAdapter tries to be a little smarter when it comes to invoking `notifyDataSetChanged()`. Many of the List interface methods return a boolean indicating if the List was actually modified or not. Why not take advantage of that? Where possible, only when the underlying ArrayList is actually modified, will the adapter signal a data set change.

### Layout Convenience
While grabbing the LayoutInflater for a given context is pretty trivial, it's amazing how big a difference it makes when you receive it in the `getView()` and `getDropDownView()` methods.

### Code Example
```java
public class MovieAdapter extends ArrayBaseAdapter<MovieItem> {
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
	
	//Easily customize your filtered results here.  Too easy!
	@Override
	public boolean isFilteredBy(MovieItem movie, CharSequence constraint) {
		return movie.title.toLowerCase(Locale.US).contains(constraint.toString().toLowerCase(Locale.US));
	}
}
```