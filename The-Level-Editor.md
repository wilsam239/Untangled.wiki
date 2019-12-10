The Level Editor is used to create new and edit existing levels.
# Attributes
- `private int edgeStartIndex`: edgeStartIndex represents the index of a vertex that an edge will start at.
- `private int edgeEndIndex`: edgeEndIndex represents the index of a vertex that an edge will end at.
# Methods
- `void addVertex(float xPos, float yPos)`: Adds a vertex to the vertices ArrayList at the position parsed.
- `void addEdge(int vertexIndexStart, int vertexIndexEnd)`: Adds an edge to the edges ArrayList from the first vertex to the second.
- `void resetEdges()`: Resets the `edgeStartIndex` and the `edgeEndIndex` variables, and calls the super methods for clearing selection and hovered vertices.
- `void update()`: An override method that handles mouse inputs specific to to the level editor, predominantly left clicking to add a vertex, and right clicking to connect edges.

