A system that allows navigation via AI, we used this to allow the dog to find the shortest way to solve the maze since the maze was generator Adjustments had to be made for the route to be calculated in real-time. Taking into account dynamic obstacles. <br />
The system is built from the definition of:<br />
* navmesh surface- The surface on which the character can walk.
* navmesh agent - The character in our case the dog went through the track calculated
* navmesh obstacle- The obstacles in our case the walls from which should be avoided and plan the route.

During the game, the dog is set different goals that need to be reached (each time a stage passes) when the ultimate goal is to find the glasses for the visually impaired.<br />
In addition, we defined the dog to wait when there is no eye contact between him and the character and wait until the character approaches him in order to continue his path is performed by a beam that is obligated from the dog's position to the character's position and checks for collision in the walls.
