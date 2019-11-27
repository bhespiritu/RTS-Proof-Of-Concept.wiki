# Flow Fields

## Terminology
**Flow Field**:
A flow field is a vector field representing the direction a unit at some position in space must go in order to get to some target position.

**Cost Field**:
A grid of values representing how difficult it is to traverse terrain at some point. It is something that is loaded and stored at map loading.

[TODO] ADD FIGURES

When it is done this way, we only have to calculate pathfinding once and then reuse it for multiple units.

# Flow Field Psuedocode

```
1. Create a Grid, dist, and set each value in the grid to Infinity (that can literally just be any ridiculously high value)
2. Set the target square(s) to 0
3. Add the target's grid index to a list
while(list is not empty)
{
   4. Get coordinate, x, from List
   for each neighbor n of x
   {
      5. Calculate new value. v = dist[x] + cost[n]
      6. If(v < dist[n]) dist[n] = v;
      7. If n was changed, add it to the list if it's not already in there.
   }
}
8. Take each gridspace in dist and assign a direction that points to the neighbor with the lowest cost
```
# Implementation
Flow Fields don't scale well. For testing purposes, we can have work with a single flow field, but at some point, something needs to change.

So here is what needs to be done. We break the map up into a grid of mini-flow fields where their grid size is set to some manageable value. By looking over the cost field, we can determine which mini-flow field has access to the other. Once we have that, we can use an A* algorithm (a pathfinding algorithm that is faster when dealing with finding one path at a time) to get a path through the mini-flow fields from the starting position to the target position.

[Add Figures]

Once we have that path, in each mini-field, we do the usual algorithm, but the target square(s) are the gridspaces that are on the side of the field that are adjacent to the next mini-flow field path.