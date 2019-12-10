The Vertex object represents a circle on the game canvas.
# Attributes
- `private PVector position`: The position PVector contains the x, y position of the vertex.
- `private int fillColour`: The fillColour int stores an integer representing the colour of the vertex. This is used to change the colour of a vertex when it is selected or hovered.
- `private boolean selected`: The selected boolean is used to change the fillColour when the the left mouse button is pressed over a vertex.
- `private boolean hovered`: The hovered boolean is used to change the fillColour when the mouse cursor is positioned over a vertex.
# Methods
- `Vertex(float x, float y)`:
- `Vertex(Vertex clone)`:
- `public float x()`:
- `public float y()`:
- `public boolean compare(Vertex other)`:
- `public void draw()`:
- `public void select()`:
- `public void hover()`:
- `public void clearHover()`:
- `public boolean hovered()`:
- `public boolean selected()`:
- `public void move(float xPos, float yPos)`:

