The Vertex object represents a circle on the game canvas.
# Attributes
- `private PVector position`: The position PVector contains the x, y position of the vertex.
- `private int fillColour`: The fillColour int stores an integer representing the colour of the vertex. This is used to change the colour of a vertex when it is selected or hovered.
- `private boolean selected`: The selected boolean is used to change the fillColour when the the left mouse button is pressed over a vertex. This is set to false by default.
- `private boolean hovered`: The hovered boolean is used to change the fillColour when the mouse cursor is positioned over a vertex. This is set to false by default.
# Methods
- `Vertex(float x, float y)`: The primary constructor for a vertex. It takes an x and y position to be used for creation.
- `Vertex(Vertex clone)`: The clone constructor for a vertex. It takes a vertex object to copy, and copies the position and select/hover variables.
- `public float x()`: Returns the x position.
- `public float y()`: Returns the y position.
- `public boolean compare(Vertex other)`: Compares the position of two vertices and returns the result.
- `public void draw()`: Uses the vertices `fillColour` attribute and the x,y position to create an ellipse at the respective location on the canvas.
- `public void select()`: Flips the `selected` attribute and changed the `fillColour` attribute as necessary.
- `public void hover()`: Sets the `hovered` attribute to `true` and sets the `fillColour` attribute to the vertex hover colour.
- `public void clearHover()`: Sets the `hovered` attribute to false.
- `public boolean hovered()`: Returns the `hovered` attribute's value.
- `public boolean selected()`: Returns the `selected` attribute's value.
- `public void move(float xPos, float yPos)`: Updates the x and y position of the vertex to the parsed positions.

