The render pipeline has been revamped using the Event Bus, instead of maintaining lists of participating components.  This has simplified things somewhat.

The render pipeline is triggered via `DispatcherQueue.TryEnqueue` and uses the unit-of-work pattern.  This allows each data update to proceed through the pipeline with the chart in a consistent state, and without conflict from other updates.

Each phase broadcasts a message on the Event Bus, and interested components respond as necessary.  Because we use events, there are no longer requirements for implementing specific interfaces; instead handlers for the `Phase_` events are registered.

The `Chart` automatically registers/unregisters all handlers of every component on enter/exit (component).  For components that must originate messages there is an interface available.

### Selecting Events
Since the Event Bus is not filtered, it is important that each `ChartComponent` only act on messages relevant to itself, e.g. that matches its `Name` or other namelike properties, e.g. `ValueAxisName` or `DataSourceName`.

For example,
* an axis `ChartComponent` must only act on messages with `AxisName` equal to its own `Name`.
* a series `ChartComponent` must only act on messages with `DataSourceName` equal to its `DataSourceName`.
* a series `ChartComponent` must only act on messages with `AxisName` equal to its `CategoryAxisName` and `ValueAxisName`.

## Phase I - Initialize Axes
Axes to reset their limits to `NaN` or fixed values as configured.

## Phase IIa - Layout
Components claim space (in DC) if necessary.  Components using the Series Area do not claim space; they use the remaining area.

## Phase IIb - Layout Complete
Notify components of final layout areas.

## Phase III - Chart Operations
The chart operation(s) are broadcast, and listening components perform the corresponding operation(s).

* Data Source commands via `CommandPort`
* Internally-generated component commands via `Binding` or `x:Bind` and `DependencyProperty` callbacks

## Phase IVa - Component Extents
After data modifications are complete, the `Phase_ComponentExtents` message is broadcast.  Components register extents on each axis used via the received `Phase_` message.  The `Chart` collects these for next phase.

## Phase IVb - Axis Extents
The collected component extents are packaged in a `Phase_AxisExtents` message and broadcast for listeners, e.g. axes.  Listeners _should_ use the listed component extents to select the ones relevant to them, compute extents, and register via received `Phase_` message.  The `Chart` collects these also for next phase.

## Phase V - Model Complete
The collected component and axis extents are packaged in a `Phase_ModelComplete` message and broadcast for listeners.  Listeners _may_ use the listed component and axis extents relevant to them, to compute Model transforms, etc.

Most components will update their Model transform in this phase.

This is for components deferring generating or placing geometry until the Model transform is stable.

## Phase VI - Transforms
Finally the Projection transform(s) are applied as necessary, based on allocated layout.

Components using `TextBlock` or other XAML elements _may_ require doing all the layout in this phase, because the XAML DC coordinate system requires M and P both stable.