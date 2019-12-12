The `UIElement` is the `abstract class` that acts as a super class for all user interface elements.
# Attributes
- `protected ArrayList<UIElement> children`: Stores all the children of a certain `UIElement`.  For example, a 'menu' element may contain several `UIButton` elements as children.

# Methods
## Getters
### Location
- `public float x()`: Returns the position of this `UIElement` on the x-axis (top left corner).
- `public float y()`: Returns the position of this `UIElement` on the y-axis (top left corner).
### Size
- `public float width()`: Returns the width of this `UIElement`.
- `public float height()`: Returns the height of this `UIElement`.

### Edges
- `public float top()`: Returns the position of the top edge of this `UIElement` (on the y-axis).
- `public float bottom()`: Returns the position of the bottom edge of this `UIElement` (on the y-axis).
- `public float left()`: Returns the position of the left edge of this `UIElement` (on the x-axis).
- `public float right()`: Returns the position of the right edge of this `UIElement` (on the x-axis).