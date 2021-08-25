The [algorithm]() initializes a complete matrix, runs a recursive DFS algorithm taking into account walls that cannot be destroyed and marking all the dead ends in order to place the objects during the game.

The maze chassis matrix is loaded and saved to an external file in order to edit and load the maze chassis in advance.

In addition, the algorithm places resources in dead ends.

The following is a description of the [recursive DFS](https://en.wikipedia.org/wiki/Depth-first_search)