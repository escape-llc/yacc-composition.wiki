Because we are now in the Land of Composition Layer, we have left the comforts of XAML and the `Style` system that goes with it.

## Element Factory
In order to decouple the mechanics of composition element creation, we are employing the _Factory Pattern_.  This gives you the freedom to implement whatever craziness necessary to provide the shapes for chart elements, including their visual attributes.

Each series has an `ElementFactory` property where you attach this logic.  Each series also supplies specific context data that implies what kind of "shape" to create, such as a Rectangle, Path, or Image.

To get you started, we provide a default element factory and a simple "style system" such that you can configure brushes, etc. for each composition element.

## Animation Factory
Likewise, animations are also decoupled and deferred to a _Factory Pattern_.

Animations are an integral part of using the Composition Layer, and we provide a default implementation that gets your charts moving!

Each series has an `AnimationFactory` property where you attach this logic.  Animations also receive context data to aid their calculations.

Currently the following animations are supported:

* Enter - element entering visual tree
* Exit - element exiting visual tree
* Offset - element moving to a new position
* TransformMatrix - chart axes changing to a new scale

This is considered the minimum amount of animation to keep all chart elements moving smoothly and not "jerking" to a new state.

Animations are also optional; if you do not supply an `AnimationFactory` you get the behavior without animation, and chart elements will "jerk" to their updated states.

### Expressions
Some elements like `TransformMatrix` require `CompositionExpression` to function correctly.  This pays off handsomely in smooth rescaling when chart elements scroll in/out and it changes the axis limits, which in turn causes a scale change, e.g., an element exiting changes the Category scale, and may also change the Value scale.

When the scale changes, chart elements become thinner/thicker/taller/shorter and without the animation, this is very "jerky".  However, the `TransformMatrix` animation coupled with the other animations, makes for a very pleasing UX as chart elements smoothly reposition and resize themselves.