Rather than playing "20 Questions" with your `ObservableCollection` event stream, we are going with a whole new way of submitting data to the chart for rendering.

The `DataSource` plays a central role again, but instead of referencing an `IEnumerable` it has a Dependency Property named `CommandPort` that you set to the value of a Data Source Operation.

The Dependency Property machinery detects the value change and submits a unit-of-work to the `Chart` via `DispatcherQueue` which provides atomic state changes represented by each operation.

## `DataSource` Operations
These are instructions for adding and removing data from the chart.

### Item States
Before we enumerate the operations, let us go over how items are maintained for processing.

Each series maintains an internal list of "items" corresponding to your data objects and any `CompositionObject`.  Each item has a state associated with it, according to its purpose:
* Enter - item was previously not visible or appearing for the first time
* Live - item was present in the previous render cycle
* Exit - item was present and is no longer visible or leaving this render cycle

Each `DataSource` operation performs specific sequence of operations based on the states of existing items, plus any modifications implied by the operation itself.

### Item Selectors
The `ElementSelector` (optional) is evaluated on all entering and live items, to determine whether to render geometry or a "hole".  This can cause additional enters and exits on existing items if they change from "selected" to "unselected".

### Element Factory
To get around the lack of XAML `Style` support in Composition Layer, you must supply an Element Factory to produce appropriate `CompositionObject`(s) to represent the series' visuals.

### Animation Factory
To simplify integration of Composition Animations, you may supply (optional) an Animation Factory; this is responsible for managing and starting the different animations for:

* Enter - component is appearing
* Exit - component is disappearing
* Offset - component is moving to a new offset
* Transform - model transform is changing

> Currently we only support `Offset` etc. because `Opacity` is a property of `Visual` and not `CompositionShape`.

### Operations
For consistency, operations *should* apply states in the same order:
* Exiting - *must* remove from visual tree
* Live - *may* update `Offset` etc. according to current position
   * *May* transition items to Entering or Exiting depending on `ElementSelector`
* Entering - *must* add to visual tree

* Clear - all items are exited.  chart is left empty.
* Reset - all Live items are exited.  all incoming items are entered.
* Add - all incoming items are entered at the head or tail, as indicated.
* Delete - items are exited from the head or tail, as indicated.
* Sliding Window - equal number of items are exited and entered at opposite ends, as indicated.