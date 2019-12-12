The `UIElement` is the `abstract class` that acts as a super class for all user interface elements.
# Attributes
- `protected ArrayList<UIElement> children`: Stores all the children of a certain `UIElement`.  For example, a 'menu' element may contain several `UIButton` elements as children.

# Methods
## Getters
### Location
- `public float x()`: Returns the position of the **top-left corner** of this `UIElement`, on the x-axis.
- `public float y()`: Returns the position of the **top left corner** of this `UIElement`, on the y-axis.
- `public float centerX()`: Returns the position of the **center** of this `UIElement`, on the x-axis.
- `public float centerY()`: Returns the position of the **center** of this `UIElement`, on the y-axis.
### Size
- `public float width()`: Returns the width of this `UIElement`.
- `public float height()`: Returns the height of this `UIElement`.

### Edges
- `public float top()`: Returns the position of the top edge of this `UIElement` (on the y-axis).
- `public float bottom()`: Returns the position of the bottom edge of this `UIElement` (on the y-axis).
- `public float left()`: Returns the position of the left edge of this `UIElement` (on the x-axis).
- `public float right()`: Returns the position of the right edge of this `UIElement` (on the x-axis).

## Setters
### Location
- `public void setX(float x)`: Sets the **x** location of this `UIElement` to the given value, and sets `xIsSet = true`.
- `public void setY(float y)`: Sets the **y** location of this `UIElement` to the given value, and sets `yIsSet = true`.
- `public void setPosition(float x, float y)`: Sets the **x** and **y** location of this `UIElement` to the given values, and sets `xIsSet = true` and `yIsSet = true`.  Equivalent to calling `setX(x)` and `setY(y)`.
### Size
- `public void setWidth(float width)`: Sets the **width** of this `UIElement` to the given value, and sets `widthIsSet = true`.
- `public void setHeight(float height)`: Sets the **width** of this `UIElement` to the given value, and sets `heightIsSet = true`.
- `public void setSize(float width, float height)`: Sets the **width** and **height** of this `UIElement` to the given values, and sets `widthIsSet = true` and `heightIsSet = true`.  Equivalent to calling `setWidth(width)` and `setHeight(height)`.
### Location and Size
- `public void setLocationAndSize(float x, float y, float width, float height)`
    - Combination of:  
        - `setX(x)`  
        - `setY(y)`  
        - `setWidth(width)`  
        - `setHeight(height)`
### Edges
- `public void setTop(float num)`  
    - Modifies the y-location and height, such that the top edge of this `UIElement` is equal to the given value; all other edge locations are maintained.
- `public void setBottom(float num)`  
    - Modifies the height, such that the bottom edge of this `UIElement` is equal to the given value; all other edge locations are maintained.
- `public void setLeft(float num)`  
    - Modifies the x-location and width, such that the left edge of this `UIElement` is equal to the given value; all other edge locations are maintained.
- `public void setRight(float num)`  
    - Modifies the width, such that the right edge of this `UIElement` is equal to the given value; all other edge locations are maintained.

## Alignment
- `public void alignTopTo(float num)`  
    - Modifies the y-location of this `UIElement` such that the top edge is in line with the given value.