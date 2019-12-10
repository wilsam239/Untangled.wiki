# The Level Interface
The Level Interface class is the super class for all level types.
## Attributes
- `public ArrayList<Vertex> vertices`: The vertices `ArrayList` stores the vertex objects in each level. It was necessary for this data structure to be an `ArrayList` due to the `LevelEditor`, which can add and remove vertices at runtime.
- `public ArrayList<Edge> edges`: The edge `ArrayList` stores the edge objects in each level. It was necessary for this data structure to be an `ArrayList` for the same reason the vertices data structure is an `ArrayList`.
- `public int counter`: The counter int is used to turn the screen red to show an invalid move. The counter is decreased after the invalid move was performed and the screen is turned red until the counter is 0.
- `public int selectedVertex`: The selectedVertex int represents the index of the vertex that has been left clicked within the vertices `ArrayList`.
- `public int mousedVertex`: The mousedVertex int is the same as the selectedVertex but is set each time the mouse moves within the bounds of any vertex. It is used for setting the hover variable in the vertex.
- `private int movesMade`: The movesMade int stores the number of movesMade since the start of the game. It is set initially to 0, and is incremented when a vertex is moved.
- `public Vertex vertexMoving`: The vertexMoving vertex object stores a copy of the vertex at `selectedVertex` in the vertices array. This is then comnpared to the new position of the selected vertex.
- `private boolean solved`: The solved boolean stores the game's status, that is, if any edges are intersecting it is false.

## Methods
- `public void draw()`: The draw function loops through the vertices and edges ArrayList's and calls theose objects draw functions.
- `public void invalidMove()`: The invalidMove function sets a counter to 10.
- `public int getNumVertices()`: The getNumVertices function returns the number of vertices in the vertices ArrayList.
- `public void update()`: The update function checks for mouse input and movement that is common to all types of levels. This includes checking for vertices being selected or hovered over, and moving vertices. 
- `public int getVertexAtMouse(float xPos, float yPos)`: The getVertexAtMouse function takes the mouses x and y position and checks if there is a vertex at that position. If there is, it returns the index of that vertex within the vertices ArrayList, otherwise it returns -1.
- `public void clearSelection()`: The clearSelection function loops through the vertices and if the selected variable is set, it flips it.
- `public void clearHover()`: The clearHover function loops through the vertices and if the hovered variable is set, it flips it.
- `public void moveVertex()`: The moveVertex function loops through the vertices ArrayList, and if any vertex's selected variable is set to true, it calls that vertex's move function, sending it the mouses x and y position.
- `private boolean checkEdgeForIntersection(Edge e1)`: The checkEdgeForIntersection function checks if the parsed edge intersects with any other in the edges ArrayList, and returns the result.
- `private boolean checkIntersection(Edge e1, Edge e2)`: The checkIntersection function checks if two edges intersect using a function stolen from a StackOverflow page or something.
- `public void checkIfSolved()`: The checkIfSolved function checks each edge for intersections, if an intersection is discovered, it stops checking the remaining edges and sets the solved variable to false. If no intersection is discovered, it sets the solved variable to true.