The render pipeline has been revamped using the Event Bus, instead of maintaining lists of participating components.  This has simplified things somewhat.

The render pipeline is triggered via `DispatcherQueue.TryEnqueue` and uses the unit-of-work pattern.  This allows each data update to proceed through the pipeline with the chart in a consistent state, and without conflict from other updates.

Each phase broadcasts a message on the Event Bus, and interested components respond as necessary.  Because we use events, there is no longer requirements for implementing specific interfaces; instead handlers for the `Phase_` events are registered.

The `Chart` automatically registers/unregisters all handlers of every component on enter/exit (component).

## Phase I - Initialize Axes
Axes to reset their limits to `NaN`.

## Phase IIa - Layout
Components claim space if necessary.  Components using the Series Area do not claim space; they use the remaining area.

## Phase IIb - Layout Complete
Notify components of final layout areas.

## Phase III - Chart Operations
The chart operation(s) from the `CommandPort` is broadcast, and components perform the corresponding operation.

* Data Source commands
* Internally-generated component commands

## Phase IVa - Component Extents
After data modifications are complete, components broadcast their extents on the Event Bus.

Axes **must** listen for these messages (and cache them), so they can accurately compute their extents for the next phase.

## Phase IVb - Axis Extents
After components extents are advertised, the axes broadcast their extents on the Event Bus.

Components **must** listen for these messages and cache them, so they can accurately compute their Model transforms.  Most components will update their Model transform upon receipt of these messages.

## Phase V - Model Complete
After axes are updated, the values necessary for the Model transform are stable.

This is for components that must defer generating or placing geometry until the Model transform is stable.

## Phase VI - Transforms
Finally the Projection transform(s) are applied as necessary, based on allocated layout.