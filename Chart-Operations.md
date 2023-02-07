Rather than playing "20 Questions" with your `ObservableCollection` event stream, we are going with a whole new way of submitting data to the chart for rendering.

The `DataSource` plays a central role again, but instead of referencing an `IEnumerable` it has a Dependency Property named `CommandPort` that you set to the value of a Data Source Operation.

## `DataSource` Operations
These are instructions for adding and removing data from the chart.

### Item States
Before we enumerate the operations, let us go over how items are maintained for processing.

Each series maintains an internal list of "items" corresponding to your data objects.  Each item has a state associated with it, according to its purpose:
* Enter - item was previously not visible or appearing for the first time
* Live - item was present in the previous render cycle
* Exit - item was present and is no longer visible or leaving this render cycle

Each `DataSource` operation performs specific sequence of operations based on the states of existing items, plus any modifications implied by the operation itself.

### Operations
* Clear - all items are exited.  chart is left empty.
* Reset - all Live items are exited.  all incoming items are entered.
* Add - all incoming items are entered at the head or tail, as indicated.
* Delete - items are exited from the head or tail, as indicated.
* Sliding Window - equal number of items are exited and entered at opposite ends, as indicated.